# Tabela de Variáveis de Produção

Esta página contém o mapeamento completo das variáveis de ambiente para ambientes de produção (Render, Vercel, Supabase, etc.). **Nunca versione arquivos `.env` reais em produção.**

## Variáveis de Banco de Dados (PostgreSQL via Supabase)

| Variável | Valor Padrão | Descrição | Onde Definir |
| -------- | ------------ | --------- | ------------ |
| `DATABASE_URL` | `postgresql://postgres:password@db:5432/postgres` | String de conexão completa para o PostgreSQL | Render (secrets) / Docker compose |
| `POSTGRES_USER` | `postgres` | Usuário do banco de dados | Supabase / Docker compose |
| `POSTGRES_PASSWORD` | `password` | Senha do banco de dados | Supabase / Docker compose |
| `POSTGRES_DB` | `postgres` | Nome do banco de dados | Supabase / Docker compose |

## Variáveis de Backend (Flask + Gunicorn)

| Variável | Valor Padrão | Descrição | Onde Definir |
| -------- | ------------ | --------- | ------------ |
| `PORT` | `10000` | Porta de escuta (obrigatória para Render) | Render / Docker compose |
| `FRONTEND_ORIGIN` | `https://seu-site.vercel.app` | Origem do frontend para CORS | Render / Vercel |
| `DATABASE_URL` | *(vazia)* | Sobreposta via secrets de produção | Render secrets |

## Variáveis de Frontend (Vercel)

| Variável | Valor Padrão | Descrição | Onde Definir |
| -------- | ------------ | --------- | ------------ |
| `VITE_API_URL` | `https://esqueceramai.onrender.com` | URL base da API para o frontend consumir | Vercel project settings |
| `FRONTEND_ORIGIN` | `https://seu-site.vercel.app` | Mismo valor do backend | Vercel secrets |

## Variáveis de Armazenamento (Supabase vs Firebase)

| Variável | Valor Padrão | Descrição | Onde Definir | Plano Necessário |
| -------- | ------------ | --------- | ------------ | ---------------- |
| `STORAGE_PROVIDER` | `supabase` | Define qual provedor usar: `supabase` ou `firebase` | `.env.example` | Ambos gratuitos para MVP |
| `SUPABASE_URL` | `https://seu-projeto.supabase.co` | URL do projeto Supabase | `.env.example` | Free tier |
| `SUPABASE_SERVICE_ROLE_KEY` | *(vazia)* | Chave de serviço do Supabase | `.env.example` | Free tier |
| `SUPABASE_STORAGE_BUCKET` | `item-images` | Bucket para upload de imagens | `.env.example` | Free tier |
| `FIREBASE_STORAGE_BUCKET` | `seu-projeto.firebasestorage.app` | Bucket do Firebase Storage | `.env.example` | **Requer Blaze (pago)** |
| `FIREBASE_CREDENTIALS_JSON` | *(vazia)* | Credenciais JSON da conta de serviço Firebase | `.env.example` | **Requer Blaze (pago)** |

## Variáveis de Rede e Monitoramento

| Variável | Valor Padrão | Descrição | Onde Definir |
| -------- | ------------ | --------- | ------------ |
| `RENDER_HEALTH_CHECK` | `true` | Ativa monitoramento automático | Render dashboard |
| `CI` | `true` | Indica execução em ambiente CI | GitHub Actions |

## Notas Importantes

1. **Nunca comite secrets reais** - Use sempre `.env.example` ou secrets do provedor (Render, Vercel, GitHub Actions).
2. **Render** exige `PORT=10000` e expõe o endpoint `/api/health` para prevenção de spin-down.
3. **Vercel** lê `VITE_API_URL` no tempo de build para injetar no frontend `app.js`.
4. **Supabase Free tier** tem limitações: conexões simultâneas, tempo de inatividade, etc.
5. **GitHub Actions** - Configure secrets no repositório: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, etc.
6. **Cron-Job.org** - Configure saúde do backend com intervalo de 12 minutos para evitar indisponibilidade no plano gratuito do Render.

## Exemplos de Configuração

### Render (Dashboard > Web Service > Environment)

```yaml
PORT: 10000
DATABASE_URL: postgresql://postgres:SUA_SENHA_AQUI@sua-db.supabase.co:5432/postgres
FRONTEND_ORIGIN: https://seu-site.vercel.app
```

### Vercel (Project > Settings > Environment Variables)

```
VITE_API_URL: https://esqueceramai.onrender.com
```

### GitHub Actions (Repository > Settings > Secrets and variables > Actions)

```
VERCEL_TOKEN: xxxxxx
VERCEL_ORG_ID: xxxxxx
VERCEL_PROJECT_ID: xxxxxx
```

### Docker Compose (Local development)

```yaml
environment:
  - PORT=10000
  - DATABASE_URL=postgresql://postgres:password@db:5432/postgres
  - FRONTEND_ORIGIN=http://localhost:5500
```