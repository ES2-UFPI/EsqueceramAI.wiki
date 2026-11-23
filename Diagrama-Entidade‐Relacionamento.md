# EsquecerAM AI — Diagrama Entidade-Relacionamento

Diagrama do **modelo em uso na branch `dev`**, gerado a partir das definições SQLAlchemy em `application/models.py` e `application/delivery/models.py`.

> As tabelas são criadas por `Base.metadata.create_all()` no startup (`init_db()`), que também adiciona colunas ausentes e sincroniza o enum `item_status` em produção. O SQL em `supabase/migrations/` é o schema histórico (nomes em português) e **não** é o modelo atual.

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : "autentica"
    USERS ||--o{ ITEMS : "cadastra"
    USERS ||--o{ NOTIFICATIONS : "recebe"
    USERS ||--o{ ITEM_CLAIMS : "reivindica"
    USERS ||--o{ ITEM_EVENTS : "origina"
    USERS ||--o{ MATCHES : "decide"
    USERS ||--o{ PASSWORD_RESET_TOKENS : "recupera senha"
    USERS ||--o| ATTENDANT_PROFILES : "matrícula"

    COLLECTION_POINTS ||--o{ ITEMS : "abriga"
    ITEMS ||--o| ITEM_IMAGES : "foto"
    ITEMS ||--o| ITEM_SECRETS : "pergunta-chave"
    ITEMS ||--o{ ITEM_CLAIMS : "recebe reivindicação"
    ITEMS ||--o{ ITEM_EVENTS : "histórico"
    ITEMS ||--o{ MATCHES : "perdido participa"
    ITEMS ||--o{ MATCHES : "encontrado participa"
    ITEMS ||--o{ DELIVERIES : "entregue em"

    MATCHES ||--o{ MATCH_NOTIFICATIONS : "avisa"
    MATCH_NOTIFICATIONS ||--o| NOTIFICATIONS : "gera"

    DELIVERIES ||--o| DELIVERY_DOCUMENTS : "documento do retirante"
    DELIVERIES ||--o| DELIVERY_RECEIPTS : "termo em PDF"
    DELIVERIES ||--o{ DELIVERY_EVENTS : "auditoria"

    USERS {
        int id PK
        text name
        text email UK
        text password_hash
        text phone
        text avatar_url
        user_role role "USER | OPERATOR_POST | ADMIN"
        int score
        bool is_active
        datetime created_at
        datetime updated_at
    }
    SESSIONS {
        text token PK
        int user_id FK
        datetime expires_at
        datetime created_at
    }
    PASSWORD_RESET_TOKENS {
        int id PK
        int user_id FK
        varchar token_hash UK
        datetime expires_at
        datetime used_at
    }
    COLLECTION_POINTS {
        int id PK
        text name
        text building
        text description
        text opening_hours
        text contact
        float latitude
        float longitude
        bool is_active
        datetime created_at
    }
    ITEMS {
        int id PK
        int user_id FK
        record_type type "LOST | FOUND"
        item_category category "ELECTRONIC | DOCUMENT | ACCESSORY"
        text title
        text description
        text color
        text brand
        text model
        json attributes
        text location
        datetime occurred_at
        item_status status
        int point_id FK
        text storage_location "local físico (staff)"
        text inventory_status "AWAITING_DROP_OFF | STORED | DELIVERED | DISPOSED"
        float latitude
        float longitude
        text image_url
        text storage_key "Supabase Storage"
        json ai_visual "análise Gemini (US12)"
        bool is_demo
        datetime created_at
        datetime updated_at
    }
    ITEM_IMAGES {
        int id PK
        int item_id FK,UK
        storage_provider provider "SUPABASE | DATABASE"
        text storage_key
        text mime_type
        int size_bytes
        blob data "fallback no banco"
        datetime created_at
    }
    ITEM_SECRETS {
        int item_id PK,FK
        text detail "detalhe confidencial"
        text question
        varchar answer_hash "HMAC"
        datetime created_at
        datetime updated_at
    }
    ITEM_CLAIMS {
        int id PK
        int item_id FK
        int claimant_id FK
        varchar status "PENDING | VERIFIED | BLOCKED"
        int attempts
        datetime last_attempt_at
        datetime verified_at
    }
    ITEM_EVENTS {
        int id PK
        int item_id FK
        int actor_id FK
        item_status status
        text note
        datetime created_at
    }
    MATCHES {
        int id PK
        int lost_item_id FK
        int found_item_id FK
        int score "0 a 100"
        json reasons
        match_status status "PENDING | CONFIRMED | REJECTED"
        int resolved_by_id FK
        datetime resolved_at
        datetime created_at
    }
    MATCH_NOTIFICATIONS {
        int id PK
        int match_id FK
        int user_id FK
        text channel "EMAIL"
        text status
        text error
        datetime sent_at
    }
    NOTIFICATIONS {
        int id PK
        int user_id FK
        notification_type type
        text title
        text body
        text link
        bool is_read
        datetime created_at
    }
    ATTENDANT_PROFILES {
        int user_id PK,FK
        varchar registration_number UK
    }
    DELIVERIES {
        int id PK
        int item_id FK
        varchar item_code
        text item_title
        text point_name
        int attendant_id FK
        text attendant_name
        varchar attendant_registration
        text recipient_name
        varchar recipient_cpf_hash
        varchar recipient_cpf_masked
        text recipient_email
        varchar status "PENDING | COMPLETED | CANCELLED | EXPIRED"
        varchar code_hash
        datetime code_expires_at
        int code_attempts
        int resend_count
        datetime confirmed_at
    }
    DELIVERY_DOCUMENTS {
        int id PK
        int delivery_id FK,UK
        varchar mime_type
        int size_bytes
        varchar sha256
        blob data
    }
    DELIVERY_RECEIPTS {
        int id PK
        int delivery_id FK,UK
        varchar verification_code
        varchar sha256
        blob pdf
    }
    DELIVERY_EVENTS {
        int id PK
        int delivery_id FK
        varchar action
        text detail
    }
```

## Regras garantidas pelo banco / código

| Regra | Como é garantida |
|---|---|
| Match liga um item `LOST` a um `FOUND` | `matches_pair_unique` em `(lost_item_id, found_item_id)` + validação no `matching_service` |
| Só item `FOUND` em ponto pode ser descartado | Critérios em `retention_service` (`type='FOUND'`, `point_id` válido, `is_demo=false`) |
| Não há dois registros de reivindicação por item/usuário | `item_claims_unique` em `(item_id, claimant_id)` |
| Bloqueio após 3 tentativas | `item_claims.status = 'BLOCKED'` (`claim_service.py`) |
| Notificação de match idempotente | `match_notifications_unique` em `(match_id, user_id, channel)` |
| CPF do retirante nunca é armazenado em claro | Apenas `recipient_cpf_hash` (HMAC) e `recipient_cpf_masked` |
| Termo de entrega imutável | `delivery_receipts` gravado uma vez, com `verification_code` + `sha256` |
| Uma imagem por item / documento / termo | colunas `unique` em `item_id`, `delivery_id` |
| Pontuação do usuário | coluna `users.score`, somada em `add_user_score()` |
