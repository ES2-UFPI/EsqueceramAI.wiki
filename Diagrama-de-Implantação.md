# 3. Diagrama de Implantação

## 3.1 Implantação física

A implantação separa o navegador do usuário, o servidor Flask (Render), o banco de dados (Supabase PostgreSQL) e os serviços externos (Supabase Storage, SMTP Brevo e Gemini Vision API).

```mermaid
flowchart LR
    subgraph CLIENTE["Nó do Usuário"]
        BROWSER["Navegador Web"]
        FRONT["Interface SSR<br/>Jinja2 + CSS + JavaScript"]
        CAMERA["Câmera / Upload de Arquivo"]
        BROWSER --> FRONT
        FRONT --> CAMERA
    end

    subgraph CLOUD["Ambiente de Nuvem"]
        subgraph APPNODE["Nó de Aplicação (Render)"]
            SERVER["Gunicorn + Flask (app.py)"]
            API["Web Views + API REST"]
            SERVICES["Services & Repositories"]
            SERVER --> API
            API --> SERVICES
        end
        subgraph DBNODE["Nó de Banco de Dados (Supabase)"]
            PG[("PostgreSQL")]
        end
        subgraph EXTNODE["Serviços Externos"]
            STORAGE["Supabase Storage"]
            SMTP["SMTP Brevo (:2525)"]
            GEMINI["Gemini Vision API"]
        end
    end

    FRONT -->|"HTTPS (HTML / JSON / multipart)"| API
    SERVICES -->|"SQLAlchemy / psycopg"| PG
    SERVICES -->|"Upload / URL assinada"| STORAGE
    SERVICES -->|"Código retirada / Match"| SMTP
    SERVICES -->|"Análise visual de foto"| GEMINI
```

## 3.2 Mapeamento dos nós

### Nó do Usuário

Executa a interface web no navegador e utiliza recursos como câmera, seleção de arquivos (fotos e documentos PDF) e formulários.

### Nó de Aplicação (Render)

Executa o backend em **Python/Flask** (`app.py` + `application/`) e é responsável por servir as páginas Jinja2, expor a API REST, autenticar usuários, processar regras de negócio, executar o matching e integrar serviços externos.

### Nó de Banco de Dados (Supabase PostgreSQL)

Armazena os dados estruturados do sistema, registros de auditoria, termos de entrega e fallback de arquivos binários quando necessário.

### Serviços externos

- **Supabase Storage:** armazenamento privado de fotos dos itens (`item-images`);
- **SMTP Brevo (porta 2525):** envio de códigos de confirmação e notificações de match;
- **Gemini Vision API:** análise visual opcional de fotos no cadastro e cruzamento (US12).

## 3.3 Comunicação entre os nós

```text
Navegador
   ↓ HTTPS (HTML / JSON / multipart)
Backend Flask (Web Views / API)
   ↓
Services
   ↓
Repositories
   ↓
PostgreSQL
```

Para imagens: `Navegador → Backend Flask → Supabase Storage` (com fallback em `DATABASE`).  
Para notificações: `Backend Flask → SMTP Brevo (:2525) → E-mail do usuário`.  
Para análise visual: `Backend Flask → Gemini Vision API → Tags/resumo visual`.

## 3.4 Escalabilidade e disponibilidade

Para o escopo atual, o **monólito modular** em Flask reduz a complexidade de implantação e atende com folga ao projeto acadêmico, mantendo separação clara em camadas para evolução futura.

---
