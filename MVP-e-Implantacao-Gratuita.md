# MVP e implantação gratuita

## Decisão de infraestrutura

O MVP será composto por:

| Camada | Serviço |
|---|---|
| Frontend | HTML, CSS e JavaScript puro na Vercel Hobby |
| Backend | Flask + Gunicorn em container Docker no Render Free |
| Banco | PostgreSQL no Supabase Free |
| Imagens | Supabase Storage Free |
| Notificações | Firebase Cloud Messaging, opcional |
| Código e CI | GitHub e GitHub Actions |

O Docker não é um serviço de hospedagem. Ele empacota a aplicação para que o
Render consiga executá-la na internet.

## Firebase Storage é pago?

Para o estado atual da documentação do Firebase, o Cloud Storage for Firebase
exige o plano Blaze, que vincula uma conta de faturamento. Portanto, ele não
atende à regra deste projeto de não utilizar serviços pagos, mesmo que o uso
seja pequeno.

Por esse motivo, o EsqueceramAI utiliza Supabase Storage. O Firebase Cloud Messaging
continua como integração opcional para notificações; o cadastro e a busca de
itens não dependem dele.

Alternativas gratuitas consideradas:

- Supabase Storage Free: escolhido para o MVP, integrado ao Supabase
  PostgreSQL;
- Cloudinary Free: alternativa possível, mas adiciona outro provedor;
- armazenamento local no Render: não recomendado, pois o filesystem de
  serviços web gratuitos não deve ser tratado como persistente;
- GitHub Releases ou repositório: inadequado para imagens enviadas por
  usuários.

O limite, a política de retenção e os termos dos planos gratuitos devem ser
verificados pela equipe antes da apresentação, pois podem mudar.

## Estrutura criada

```text
EsqueceramAI/
├── .github/workflows/ci.yml
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── .env.example
│   └── tests/test_app.py
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── .gitignore
└── render.yaml
```

## Rotas do MVP

### Health check

```text
GET /api/health
200 {"status": "healthy"}
```

O Render utiliza a mesma rota no `render.yaml`. Um monitor externo pode
consultá-la, mas pings frequentes para evitar o spin down podem contrariar as
políticas do provedor e não garantem disponibilidade permanente.

### Cadastro

```text
POST /api/items
POST /api/itens
Content-Type: multipart/form-data
```

O backend aceita os campos `tipo_registro`, `descricao`, `categoria`,
`localizacao`, `data_ocorrencia`, `cor`, `marca`, `modelo` e o arquivo opcional
`imagem`.

### Listagem

```text
GET /api/items
GET /api/itens
```

O backend mantém as duas grafias durante a transição entre a documentação em
português e o código.

## Configuração do Render

1. Conecte o repositório GitHub ao Render.
2. Use o `render.yaml` ou crie um Web Service com Docker.
3. Configure `DATABASE_URL`, `FRONTEND_ORIGIN`, `SUPABASE_URL`,
   `SUPABASE_SERVICE_ROLE_KEY` e `SUPABASE_STORAGE_BUCKET` como secrets.
4. Não publique service role keys, tokens ou credenciais Firebase.
5. Aponte o health check para `/api/health`.

O `Dockerfile` usa Gunicorn na porta `10000`, conforme exigido pelo contrato
de implantação do backend.

## Configuração da Vercel

1. Importe o repositório.
2. Configure o diretório `frontend`.
3. Publique como site estático.
4. Ajuste `API_URL` em `frontend/app.js` para a URL pública do Render.
5. Configure `FRONTEND_ORIGIN` no Render com a URL final da Vercel.

## GitHub Actions

O workflow `.github/workflows/ci.yml` instala as dependências do backend e
executa os testes em cada push para `main`/`dev` e em cada Pull Request.
Credenciais reais não são necessárias para o teste de health check.

## Texto sugerido para a issue

### Título

`Criar MVP e configurar infraestrutura gratuita do sistema`

### Descrição

```markdown
## Objetivo

Criar a estrutura inicial funcional do Esqueceram AI e preparar a implantação
gratuita integrada ao GitHub.

## Escopo

- [ ] Criar o frontend estático em `/frontend`.
- [ ] Criar o backend Flask em `/backend`.
- [ ] Implementar `GET /api/health`.
- [ ] Implementar cadastro e listagem básica de itens.
- [ ] Persistir itens no PostgreSQL do Supabase.
- [ ] Configurar upload opcional de imagens no Supabase Storage.
- [ ] Criar `requirements.txt` e `Dockerfile`.
- [ ] Configurar execução com Gunicorn na porta 10000.
- [ ] Criar `.env.example` sem secrets reais.
- [ ] Criar workflow do GitHub Actions para testes.
- [ ] Criar configuração `render.yaml`.
- [ ] Documentar deploy na Vercel e no Render.
- [ ] Documentar que Firebase Storage não será utilizado no MVP por exigir
      o plano Blaze.

## Critérios de aceite

- [ ] O workflow do GitHub Actions passa sem banco ou credenciais reais.
- [ ] `GET /api/health` retorna HTTP 200 e
      `{"status": "healthy"}`.
- [ ] O backend inicia com Docker e Gunicorn na porta 10000.
- [ ] O frontend consegue consultar a API configurando apenas a URL pública.
- [ ] Secrets não aparecem no repositório.
- [ ] A documentação descreve os limites e riscos dos planos gratuitos.

## Relações

Parent: definir a história de infraestrutura ou relacionar à história de
cadastro de itens.
```

## História de usuário

Se o time organiza o backlog por comportamento do usuário, a infraestrutura
deve ser registrada como tarefa técnica, não como uma nova história de usuário.
Uma história complementar seria:

> Como equipe de desenvolvimento, quero uma infraestrutura gratuita e
> reproduzível para publicar o MVP e validar o sistema na internet sem
> depender do computador de um integrante.
