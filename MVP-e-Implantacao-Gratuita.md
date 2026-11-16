# MVP e implantação gratuita

## Decisão de infraestrutura

A aplicação atual é um monólito modular Flask (renderização SSR com templates Jinja2 + API REST) hospedado integralmente de forma gratuita:

| Camada | Serviço |
|---|---|
| Aplicação Web + API | Flask + Gunicorn + Jinja2 em container Docker no Render Free |
| Banco de Dados | PostgreSQL no Supabase Free |
| Imagens | Supabase Storage Free (bucket privado `item-images` com fallback em banco) |
| Notificações por E-mail | SMTP via Brevo Free (porta `2525`) |
| Análise Visual (IA) | Gemini Vision API (tier gratuito do Google AI Studio) |
| Código, CI e Agendamento | GitHub e GitHub Actions |

O Docker empacota a aplicação (`Dockerfile` na raiz) para que o Render consiga executá-la na internet.

## Por que Supabase Storage e SMTP (Brevo)

- **Supabase Storage Free:** integrado ao mesmo projeto PostgreSQL do Supabase, sem necessidade de conta de faturamento. Quando `SUPABASE_URL` e `SUPABASE_SERVICE_ROLE_KEY` não estão configuradas, o sistema usa automaticamente o fallback na tabela `item_images`.
- **Armazenamento local no Render:** não recomendado, pois o filesystem de serviços web gratuitos é efêmero.
- **SMTP na porta `2525`:** instâncias gratuitas do Render bloqueiam saída nas portas `25`, `465` e `587`, por isso a aplicação utiliza a porta `2525` (aceita pela Brevo).

## Estrutura atual

```text
EsqueceramAI/
├── .github/workflows/
│   ├── ci.yml
│   └── verificar_itens_vencidos.yml
├── application/
│   ├── api/
│   ├── delivery/
│   ├── jobs/
│   ├── repositories/
│   ├── services/
│   └── web/
├── tests/
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yaml
├── .env.example
└── render.yaml
```

## Rotas principais

### Health check

```text
GET /api/health
200 {"status": "healthy"}
```

### Cadastro e listagem

```text
POST /api/items   (multipart/form-data com foto opcional)
GET  /api/items
```

*(A camada de compatibilidade `/api/itens` também é mantida em `application/api/mvp.py`.)*

## Configuração do Render

1. Conecte o repositório GitHub ao Render.
2. Use o `render.yaml` ou crie um Web Service com Docker na raiz.
3. Configure `DATABASE_URL`, `SECRET_KEY`, `APP_BASE_URL`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET`, `SMTP_*` e `GEMINI_API_KEY` como variáveis/secrets de ambiente.
4. Nunca publique service role keys, chaves SMTP ou API keys no repositório.
5. Aponte o health check para `/api/health`.

## GitHub Actions

- `.github/workflows/ci.yml`: executa `pytest` a cada push e Pull Request.
- `.github/workflows/verificar_itens_vencidos.yml`: executa diariamente a rotina de caducidade de 90 dias (`python -m application.jobs.stale_items`).
