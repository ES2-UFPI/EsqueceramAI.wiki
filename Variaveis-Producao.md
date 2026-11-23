# Tabela de Variáveis de Produção

Esta página mapeia as variáveis de ambiente reais usadas pela aplicação (`app.py` / `application/`), alinhadas com `.env.example` e `render.yaml`. **Nunca versione arquivos `.env` reais.**

## Aplicação Web e Banco de Dados

| Variável | Valor Padrão / Exemplo | Descrição | Onde Definir |
| :--- | :--- | :--- | :--- |
| `PORT` | `10000` | Porta de escuta do servidor Gunicorn/Flask | Render / Docker Compose |
| `APP_BASE_URL` | `https://esqueceramai.onrender.com` | URL pública usada nos links de notificações por e-mail | Render |
| `SECRET_KEY` | *(segredo aleatório)* | Chave de sessão Flask e fallback de HMAC | Render (secret) |
| `CLAIM_HMAC_KEY` | *(opcional)* | Chave dedicada para hash HMAC das respostas de posse (se omitida, usa `SECRET_KEY`) | Render (secret) |
| `DELIVERY_HMAC_KEY` | *(opcional)* | Chave dedicada do módulo de entrega (código/termo; se omitida, usa `SECRET_KEY`) | Render (secret) |
| `DATABASE_URL` | `postgresql://...` | String de conexão PostgreSQL (Supabase em produção; omitida usa SQLite local `esqueceram.db`) | Render (secret) / Compose |
| `FRONTEND_ORIGIN` | `http://localhost:10000` | Origem única usada como fallback de CORS quando `CORS_ORIGINS` não existe | Render / `.env` |
| `CORS_ORIGINS` | `http://localhost:10000` | Origens permitidas em CORS (separadas por vírgula; não use `*` em produção) | Render |

## Armazenamento de Imagens (Supabase Storage)

| Variável | Valor Padrão / Exemplo | Descrição | Onde Definir |
| :--- | :--- | :--- | :--- |
| `SUPABASE_URL` | `https://SEUPROJETO.supabase.co` | URL base do projeto Supabase (sem `/rest/v1`) | Render |
| `SUPABASE_SERVICE_ROLE_KEY` | `sb_secret_...` | Chave secreta usada **apenas** no backend para upload e URLs assinadas | Render (secret) |
| `SUPABASE_STORAGE_BUCKET` | `item-images` | Bucket privado de imagens | Render / `.env` |

*(Quando `SUPABASE_URL` ou `SUPABASE_SERVICE_ROLE_KEY` não estão definidas, o sistema usa automaticamente o fallback `DATABASE` na tabela `item_images`. O diagnóstico de produção fica em `GET /api/health/storage`, restrito a admin.)*

## E-mail / SMTP (Render gratuito exige porta 2525)

| Variável | Valor Padrão / Exemplo | Descrição | Onde Definir |
| :--- | :--- | :--- | :--- |
| `EMAIL_BACKEND` | `console` (local) / `smtp` (prod) | Se `console`, imprime o e-mail apenas nos logs | Render / `.env` |
| `SMTP_HOST` | `smtp-relay.brevo.com` | Host do servidor SMTP | Render |
| `SMTP_PORT` | `2525` | Porta SMTP (`25`, `465` e `587` são bloqueadas no plano gratuito do Render) | Render |
| `SMTP_USER` | *(login SMTP)* | Usuário de autenticação SMTP | Render |
| `SMTP_PASSWORD` | *(chave SMTP)* | Senha/chave SMTP | Render (secret) |
| `SMTP_FROM` | `Esqueceram AI <remetente@verificado>` | Remetente **verificado** no provedor SMTP | Render |
| `SMTP_STARTTLS` | `true` | Habilita STARTTLS na conexão SMTP | Render |

## Regras de Negócio e Rotinas Agendadas

| Variável | Valor Padrão | Descrição | Onde Definir |
| :--- | :--- | :--- | :--- |
| `STORAGE_RETENTION_DAYS` | `90` | Prazo de guarda (em dias) para caducidade automática (US08) | Render / GitHub Actions Secret |
| `DELIVERY_REQUIRE_CHECKOUT` | `false` | Se `true`, exige termo de retirada concluído antes de marcar item como `DELIVERED` | Render |
| `MATCH_NOTIFY_THRESHOLD` | `75` | Score mínimo (0–100) para disparar notificação/e-mail de match automático | Render / `.env` |
| `DEMO_LOGIN_DISABLED` | *(vazio)* | Se `true`, desativa o login de 1 clique das contas demo (`POST /api/auth/demo`) | Render |
| `GEMINI_API_KEY` | *(opcional)* | Chave da API Gemini Vision para análise visual de fotos no cadastro e matching (US12) | Render (secret) |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Modelo multimodal padrão usado pelo `vision_service.py` (há fallback automático para modelos alternativos) | Render / `.env` |

## Contas de demonstração

As contas demo são criadas de forma idempotente por `seed_service.py`. Todas usam a senha **`esqueceram123`** e também podem ser acessadas em 1 clique pelo botão **Testar sem cadastro** (`POST /api/auth/demo`):

| Persona | E-mail | Papel |
| :--- | :--- | :--- |
| `arthur` | `rabeloarthur13@gmail.com` | `USER` |
| `ana` | `ana@ufpi.edu.br` | `USER` (itens perdidos + matches) |
| `carlos` | `carlos@ufpi.edu.br` | `USER` (itens encontrados) |
| `renata` | `operador@ufpi.edu.br` | `OPERATOR_POST` (atendente do posto) |
| `marcos` | `admin@ufpi.edu.br` | `ADMIN` (painel, logs, IA) |
