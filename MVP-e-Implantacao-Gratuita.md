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

- `.github/workflows/ci.yml`: valida a sintaxe do Python, roda os testes básicos (`tests/test_app.py`), os testes de JavaScript do frontend (`node --test`) e o lint de YAML em cada push/PR para `main`/`dev`.
- `.github/workflows/pytest.yml` (**Backend TDD Tests**): sobe um PostgreSQL 16 de serviço e roda a suíte completa com cobertura (`pytest --cov=application`). É o job de qualidade principal.
- `.github/workflows/verificar_itens_vencidos.yml`: executa diariamente a rotina de caducidade de 90 dias (`python -m application.jobs.stale_items`).
- `.github/workflows/stale-items.yml`: variante da rotina diária, só roda quando a variável de repositório `ENABLE_STALE_ITEMS_CRON` é `true` (ou por disparo manual).

### Estado atual do CI

Todos os jobs devem passar em `dev`. O último push que introduziu o 4º login de demonstração (`arthur`) deixou **3 testes desatualizados** em `tests/application/test_seed_order.py` (a contagem de usuários no seed mudou de 7 para 8). Ver [Roteiro de Demonstração](Roteiro-de-Demonstracao) para o plano da apresentação; a correção desses testes é uma pendência técnica registrada.
