# 7. API — Visão Arquitetural

Documentação alinhada às rotas reais implementadas em `application/api/routes.py`, `application/api/mvp.py`, `application/delivery/api.py` e `application/web/views.py` (branch `dev`). Requisições sem arquivo usam `application/json`; uploads usam `multipart/form-data`.

> **Sessão:** o login grava um token opaco em cookie `httpOnly` (`esqueceram_session`). As rotas privadas aceitam esse cookie ou o cabeçalho `Authorization: Bearer <token>`.

## Saúde e Autenticação (`/api`)

```text
GET   /api/health                    # status da aplicação e número de usuários
GET   /api/health/storage            # diagnóstico do Storage (requer admin): provider, bucket, chaves
POST  /api/auth/register             # {"name","email","password",...}
POST  /api/auth/login                # {"email","password"} → {"user": {...}}
POST  /api/auth/demo                 # {"persona":"ana"|"carlos"|"renata"|"marcos"|"arthur"} → login de 1 clique
POST  /api/auth/recover              # solicita recuperação de senha por e-mail
POST  /api/auth/logout
GET   /api/auth/me
PATCH /api/auth/me                   # atualiza perfil
PATCH /api/auth/password             # altera a senha
```

> O campo de senha da API chama-se **`password`**. Os formulários web usam `senha`, mas a API não.

## Itens, Imagens e Inventário do Posto (`/api`)

```text
GET    /api/items             # q, tipo, categoria, status, local, cor, marca, modelo, de, ate, ordem, pagina, lat, lng, raio
POST   /api/items             # multipart/form-data obrigatório (campo image opcional)
GET    /api/items/<id>        # detalhe (oculta detalhe confidencial e local físico para não-staff)
PATCH  /api/items/<id>        # edição (multipart) ou mudança de status (JSON)
DELETE /api/items/<id>
PATCH  /api/items/<id>/inventory   # exclusivo atendente/admin: localização física e máquina de estados
GET    /api/operador/inventario    # busca rápida por código físico ESQ-XXXXX, ponto e estado
GET    /api/images/<id>            # exige login; URL assinada (300 s) ou bytes do fallback em banco
POST   /api/vision/analyze         # analisa foto (JPG/PNG/WebP) via Gemini Vision e sugere campos
```

*(A camada de compatibilidade `/api/itens` e `/api/postos` continua em `application/api/mvp.py`.)*

## Posse e Correspondências (`/api`)

```text
GET   /api/items/<id>/challenge   # pergunta de segurança (sem expor o detalhe confidencial)
POST  /api/items/<id>/claim       # valida a resposta do reclamante (bloqueia após 3 erros)
GET   /api/matches                # ?status=PENDING|CONFIRMED|REJECTED
PATCH /api/matches/<id>           # {"action":"confirm"|"reject","note":"..."}
```

## Entrega com Termo de Retirada (`/api`)

```text
GET  /api/attendant/registration
PUT  /api/attendant/registration      # matrícula do atendente
GET  /api/deliveries
POST /api/deliveries                  # multipart/form-data (CPF + documento JPG/PNG/WebP/PDF)
GET  /api/deliveries/<id>
POST /api/deliveries/<id>/confirm     # valida código de 6 dígitos enviado por e-mail
POST /api/deliveries/<id>/resend
POST /api/deliveries/<id>/cancel
POST /api/deliveries/<id>/verify      # confere CPF (via HMAC) e integridade do termo
GET  /api/deliveries/<id>/receipt     # termo de retirada em PDF
GET  /api/deliveries/<id>/document    # documento do retirante (restrito)
```

## Pontos, Notificações e Administração (`/api`)

```text
GET   /api/points                     # ?todos=1 inclui pontos inativos
POST  /api/points                     # admin/atendente
PATCH /api/points                     # {"id": <id>, ...campos} — o id vai no corpo, não na URL
GET   /api/notifications              # lista + contador de não lidas
PATCH /api/notifications              # {"all": true} marca todas, ou {"id": <id>} marca uma
GET   /api/admin/users                # admin: busca por q e/ou papel
PATCH /api/admin/users                # {"userId": <id>, "role": "...", "isActive": true/false}
```

### Telas web (Jinja2 SSR)

As rotas `/painel/*` e `/itens/*` são views web (não API JSON):

```text
/                          /entrar            /cadastrar         /recuperar-senha   /redefinir-senha
/itens                     /itens/<id>        /correspondencias/<id>
/painel                    /painel/itens      /painel/itens/novo  /painel/itens/<id>/editar
/painel/matches            /painel/notificacoes   /painel/perfil  /painel/pontos
/painel/operador           /painel/itens/<id>/etiqueta
/painel/descarte           /painel/descarte.csv
/painel/entregas           /painel/entregas/nova  /painel/entregas/<id>
/painel/admin              /painel/admin/logs     /painel/admin/ia
```

---

Voltar para [Home](Home).
