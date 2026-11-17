# 5. Regras Arquiteturais

## 5.1 Regra de acesso ao banco

O cliente nunca acessa diretamente o banco de dados. Toda operação passa pelo backend Flask:

```text
Cliente → Controller (Web/API) → Service → Repository → PostgreSQL
```

## 5.2 Regra dos Controllers

Controllers (`application/api/routes.py`, `application/web/views.py`, `application/delivery/api.py`, `application/delivery/web.py`) recebem requisições, aplicam `@controller` / `@login_required`, validam entradas básicas, delegam as regras aos Services e retornam HTML (Jinja2) ou JSON.

## 5.3 Regra dos Services

Services (`application/services/*.py` e `application/delivery/service.py`) concentram as regras de negócio, coordenam múltiplos repositórios e utilizam `atomic()` (`application/models.py`) quando a operação precisa ser transacional.

## 5.4 Regra dos Repositories

Repositories (`application/repositories/*.py` e `application/delivery/repository.py`) encapsulam as consultas e persistência via SQLAlchemy.

## 5.5 Regra de arquivos e imagens

- **Fotos de itens (`application/services/storage_service.py`):** aceitam apenas JPG, PNG e WebP (até 3 MB). Quando `SUPABASE_URL` e `SUPABASE_SERVICE_ROLE_KEY` estão configuradas, são gravadas no bucket privado `item-images` com URL assinada temporária (300 s); caso contrário, usam o fallback `DATABASE`. A rota `/api/images/<id>` exige usuário autenticado.
- **Documentos de retirada (`application/delivery/documents.py`):** aceitam JPG, PNG, WebP e **PDF** (até 5 MB), validados pela assinatura binária do arquivo (`sniff_mime()`).

## 5.6 Regra de notificações

- Correspondências com alta pontuação disparam notificações internas (`notifications` / `match_notifications`) e e-mail via `application/delivery/email_service.py` de forma idempotente.
- Em desenvolvimento sem SMTP configurado (`EMAIL_BACKEND=console`), o sistema imprime o conteúdo no console sem bloquear o fluxo.

## 5.7 Regra de estados e ciclo de vida

- **Status do item (`Item.status`):** `OPEN`, `RESERVED`, `RETURNED`, `DELIVERED`, `ARCHIVED` e `AVAILABLE_FOR_DISPOSAL`. O status `DELIVERED` é protegido: alterações manuais são bloqueadas (`409`) quando não passam pelo termo de retirada.
- **Ciclo de vida físico no posto (`Item.inventory_status`):** segue a máquina de estados em `application/domain.py` e `application/services/inventory_service.py`:

```text
AWAITING_DROP_OFF (Aguardando entrega no posto)
        ↓
     STORED (Armazenado · com localização física interna exclusiva para atendentes)
     ↙    ↘
DELIVERED  DISPOSED (Descartado/Doado)
```

### Detalhamento dos status públicos e de busca (`Item.status`)

| Status | Quando é definido | Observação / Regra de negócio |
| :--- | :--- | :--- |
| `OPEN` | Padrão ao cadastrar qualquer item | Participa da busca pública, do matching e (se `FOUND` em ponto) da contagem de 90 dias. |
| `RESERVED` | Ao confirmar uma correspondência (`decide_match`) | Indica retirada combinada com provável dono. **Não** expira automaticamente na rotina de 90 dias. |
| `RETURNED` | Marcação manual de devolução (`PATCH /api/items/<id>`) | Status final para itens devolvidos fora do termo presencial. |
| `DELIVERED` | Exclusivo ao concluir entrega com termo PDF (`/painel/entregas/nova`) | Alteração manual via API retorna `409`. Sincroniza `inventory_status = DELIVERED`. |
| `ARCHIVED` | Arquivamento manual ou ao concluir descarte (`DISPOSED`) | Sai da listagem pública e do matching. |
| `AVAILABLE_FOR_DISPOSAL` | Rotina diária `stale_items` (após 90 dias) ou ajuste manual | Visível em `/painel/descarte` com registro de auditoria em `item_events`. |

### Critérios exatos da caducidade / painel de descarte (US08)

Um item só entra no painel `/painel/descarte` e na rotina `python -m application.jobs.stale_items` quando **todas** estas condições são verdadeiras simultaneamente:

1. `type = 'FOUND'` (itens `LOST` não ocupam espaço físico no posto);
2. `status IN ('OPEN', 'AVAILABLE_FOR_DISPOSAL')` (itens `RESERVED`, `RETURNED`, `DELIVERED` ou `ARCHIVED` não entram);
3. `point_id` vinculado a um ponto de coleta válido;
4. `is_demo = false` (itens demonstrativos são ignorados);
5. `created_at < now - STORAGE_RETENTION_DAYS` (padrão: mais de 90 dias);
6. Sem reivindicação ativa em `item_claims` (`status != 'BLOCKED'`). Reivindicações `PENDING` ou `VERIFIED` protegem o item contra descarte.

### Sincronização com o pipeline físico do posto (`Item.inventory_status`)

- Ao concluir uma entrega em `/painel/entregas/nova`, `change_item_status()` atualiza tanto `Item.status = DELIVERED` quanto `Item.inventory_status = DELIVERED`.
- Ao mover um item para `DISPOSED` no painel do posto (`/painel/operador`), `inventory_service.py` também arquiva o registro (`Item.status = ARCHIVED`) para removê-lo da busca pública.

---
