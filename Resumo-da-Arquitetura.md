# 8. Resumo da Arquitetura

```text
┌──────────────────────────────────────────────────────────┐
│                        CLIENTE                           │
│   Navegador Web · Templates Jinja2 (SSR) + CSS + JS      │
└────────────────────────────┬─────────────────────────────┘
                             │
                HTTPS (HTML / JSON / multipart)
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                 BACKEND FLASK (app.py)                   │
│                                                          │
│  Web Views / API Routes (@controller, @login_required)   │
│                         ↓                                │
│  Services (item, claim, inventory, matching, retention,  │
│            storage, vision, auth, stats, delivery)       │
│                         ↓                                │
│  Repositories (items, points, users, engagement,         │
│                delivery) + atomic()                      │
└──────────────┬───────────────────────────┬───────────────┘
               │                           │
               ▼                           ▼
      ┌────────────────┐        ┌──────────────────────────┐
      │   PostgreSQL   │        │  Serviços Externos       │
      │   (Supabase /  │        │  · Supabase Storage      │
      │    SQLite dev) │        │    (bucket privado)      │
      └────────────────┘        │  · SMTP (Brevo :2525)    │
                                │  · GitHub Actions (Cron) │
                                └──────────────────────────┘
```

A aplicação atual é um **monólito modular em camadas** construído em Python + Flask (`app.py` + pacote `application/`), servindo tanto as páginas web (renderização no servidor com Jinja2 + CSS + JS em `application/web/` e `application/delivery/`) quanto a API REST (`/api/*`).

## Padrões de Projeto Adotados e Onde Estão no Código

| Padrão | Onde é aplicado | Objetivo no projeto |
| :--- | :--- | :--- |
| **Arquitetura em Camadas + Repository** | `application/api/`, `application/web/` ➔ `application/services/` ➔ `application/repositories/` e `application/delivery/` | Isola rotas HTTP, regras de negócio e acesso ao banco (SQLAlchemy), facilitando testes unitários e de integração. |
| **Application Factory** | `application/__init__.py` (`create_app()`) | Centraliza criação da instância Flask, registro de Blueprints (`api`, `mvp`, `web`, `delivery`), provider JSON e tratamento global de erros. |
| **Decorator** | `application/http.py` (`@controller`), `application/web/views.py` (`@login_required`) | Padroniza tratamento de exceções (`ApiError`), cabeçalhos/sessão e controle de acesso por papel (`USER`, `OPERATOR_POST`, `ADMIN`). |
| **Unit of Work (Transação Atômica)** | `application/models.py` (`_AtomicSession` + `atomic()`), usado em `retention_service.py` e `delivery/service.py` | Garante atomicidade ("tudo ou nada") em operações compostas (ex.: atualizar status + gerar termo PDF + registrar auditoria + pontuar usuário). |
| **Strategy / Provider por Configuração** | `application/services/storage_service.py` (`storage_provider()`), `application/delivery/email_service.py` (`backend_name()`) | Alterna em tempo de execução entre Supabase Storage ou fallback em banco (`DATABASE`) e entre envio `smtp` ou `console`. |
| **State Machine (Máquina de Estados)** | `application/domain.py` (`INVENTORY_TRANSITIONS`), `application/services/inventory_service.py`, `application/services/item_service.py` | Impõe transições válidas no posto (`AWAITING_DROP_OFF` ➔ `STORED` ➔ `DELIVERED` / `DISPOSED`) e bloqueia alterações indevidas com HTTP `409`. |
| **Post-Redirect-Get (PRG)** | `application/web/views.py` e `application/delivery/web.py` | Evita reenvio duplicado de formulários web após `POST`, redirecionando (`302`) com mensagens `flash()`. |
