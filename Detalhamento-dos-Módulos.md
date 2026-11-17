# 2. Detalhamento dos Módulos

## 2.1 Objetivo

Esta seção descreve os módulos principais do **Esqueceram AI**, suas responsabilidades, funcionalidades, classes mais relevantes e os padrões de projeto utilizados.

O detalhamento prioriza os módulos centrais da aplicação e apresenta diagramas nos pontos em que eles são mais relevantes.

## 2.2 Padrões de Projeto Utilizados

Na implementação atual (`application/`), os padrões adotados diretamente no código são:

| Padrão | Onde é aplicado | Justificativa |
|---|---|---|
| **Repository + Service Layer** | `application/repositories/` e `application/services/` (`application/delivery/`) | Separa regras de negócio das consultas SQLAlchemy e dos controllers HTTP. |
| **Application Factory** | `application/__init__.py` (`create_app()`) | Centraliza a criação do app Flask, registro dos Blueprints (`api`, `mvp`, `web`, `delivery`) e handlers globais. |
| **Decorator** | `application/http.py` (`@controller`) e `application/web/views.py` (`@login_required`) | Padroniza tratamento de `ApiError`, respostas JSON e controle de acesso por papel (`USER`, `OPERATOR_POST`, `ADMIN`). |
| **Unit of Work** | `application/models.py` (`_AtomicSession` + `atomic()`) | Garante transações atômicas ("tudo ou nada") em `retention_service.py` e `delivery/service.py`. |
| **Strategy / Provider** | `storage_service.py` (`storage_provider()`) e `email_service.py` (`backend_name()`) | Alterna em tempo de execução entre Supabase Storage ou `DATABASE`, e entre `smtp` ou `console`. |
| **State Machine** | `application/domain.py` (`INVENTORY_TRANSITIONS`) e `inventory_service.py` | Impõe transições válidas no posto (`AWAITING_DROP_OFF` ➔ `STORED` ➔ `DELIVERED` / `DISPOSED`), retornando `409` em transições inválidas. |
| **Post-Redirect-Get (PRG)** | `application/web/views.py` e `application/delivery/web.py` | Evita reenvio de formulários após `POST` usando `redirect()` (`302`) e `flash()`. |

*(Nota: a proposta inicial da Sprint 1 previa `Abstract Factory` por categoria de item e `Observer` com `FCMClient`; na evolução do projeto, as categorias passaram a ser configuradas declarativamente em `domain.CATEGORY_FIELDS` + JSON `attributes`, e as notificações passaram a ser disparadas diretamente por `matching_service.py` + `email_service.py`.)*

## 2.3 Visão Geral dos Módulos

| Módulo | Responsabilidade geral |
|---|---|
| Acesso e Perfil | Gerencia cadastro, autenticação e dados do usuário |
| Gestão de Itens | Gerencia itens perdidos e encontrados |
| Busca e Filtros | Permite localizar itens e restringir resultados |
| Match | Compara itens e identifica possíveis correspondências |
| Notificações | Informa usuários sobre eventos importantes |
| Postos de Coleta | Gerencia locais de entrega e retirada |
| Recompensas | Gerencia pontos e recompensas associados aos achados |
| Recuperação | Controla confirmação de propriedade, reserva e devolução |

## 2.4 Módulo de Acesso e Perfil

### Descrição

Controla as contas dos usuários e as informações necessárias para identificar cada participante.

### Funcionalidades

- cadastrar usuário;
- realizar login e logout;
- manter sessão autenticada;
- consultar e atualizar perfil;
- controlar permissões de acesso.

### Classes principais

`Usuario`, `Perfil`, `UsuarioController`, `UsuarioService` e `UsuarioRepository`.

## 2.5 Módulo de Gestão de Itens

### Descrição

Responsável pelo cadastro e manutenção dos objetos perdidos e encontrados. Cada registro pode conter descrição, categoria, cor, marca, modelo, localização, data, fotografia, tipo de registro e estado atual.

### Funcionalidades

- cadastrar item perdido;
- cadastrar item encontrado;
- editar informações;
- consultar item;
- alterar estado;
- associar fotografia;
- informar localização;
- classificar categoria;
- encaminhar o item ao processo de Match.

### Classes principais

`Item`, `ItemEletronico`, `ItemDocumento`, `ItemAcessorio`, `ItemController`, `ItemService` e `ItemRepository`.

### Diagrama de Classes

```mermaid
classDiagram
    class Item {
        <<abstract>>
        +Long id
        +String descricao
        +String cor
        +String imagemUrl
        +String localizacao
        +StatusItem status
        +TipoRegistro tipoRegistro
    }
    class ItemEletronico {
        +String marca
        +String modelo
    }
    class ItemDocumento {
        +String tipoDocumento
        +String orgaoEmissor
    }
    class ItemAcessorio {
        +String material
        +String marca
    }
    class Usuario {
        +Long id
        +String nome
        +String email
    }
    class PostoColeta {
        +Long id
        +String nome
        +String endereco
    }
    class ItemRepository {
        +salvar(item)
        +buscarPorId(id)
        +buscarPorFiltros(filtros)
    }

    Item <|-- ItemEletronico
    Item <|-- ItemDocumento
    Item <|-- ItemAcessorio
    Usuario "1" --> "0..*" Item : registra
    PostoColeta "0..1" --> "0..*" Item : recebe
    ItemRepository --> Item : persiste
```

### Padrão aplicado — Abstract Factory

O **Abstract Factory** será utilizado para criar objetos específicos conforme a categoria do item. Um eletrônico pode possuir marca e modelo, enquanto um documento pode possuir tipo e órgão emissor.

```mermaid
classDiagram
    class Item {
        <<abstract>>
    }
    class ItemEletronico
    class ItemDocumento
    class ItemAcessorio
    class ItemFactory {
        <<interface>>
        +criarItem(dados) Item
    }
    class EletronicoFactory {
        +criarItem(dados) Item
    }
    class DocumentoFactory {
        +criarItem(dados) Item
    }
    class AcessorioFactory {
        +criarItem(dados) Item
    }

    Item <|-- ItemEletronico
    Item <|-- ItemDocumento
    Item <|-- ItemAcessorio
    ItemFactory <|.. EletronicoFactory
    ItemFactory <|.. DocumentoFactory
    ItemFactory <|.. AcessorioFactory
    EletronicoFactory --> ItemEletronico : cria
    DocumentoFactory --> ItemDocumento : cria
    AcessorioFactory --> ItemAcessorio : cria
```

### Benefícios

- encapsula a criação dos objetos;
- reduz condicionais no código de negócio;
- facilita a inclusão de novas categorias;
- separa a responsabilidade de criação;
- reduz o acoplamento entre serviços e tipos concretos.

## 2.6 Módulo de Busca e Filtros

### Descrição

Permite encontrar registros de itens utilizando características fornecidas no cadastro.

### Funcionalidades

- buscar por descrição;
- filtrar por categoria;
- filtrar por localização;
- filtrar por data;
- filtrar por cor;
- filtrar por marca;
- combinar filtros;
- consultar possíveis itens relacionados.

### Classes principais

`BuscaService`, `FiltroItem`, `BuscaController` e `ItemRepository`.

A busca fornece candidatos e não deve ser considerada, sozinha, como confirmação de propriedade.

## 2.7 Módulo de Match

### Descrição

Compara características de itens perdidos e encontrados para identificar possíveis correspondências.

Podem ser consideradas características como categoria, descrição, cor, marca, modelo, localização, período aproximado e fotografia, quando disponível.

O resultado deve ser tratado como **possível correspondência**, e não como prova automática de propriedade.

### Funcionalidades

- receber item encontrado;
- buscar itens perdidos candidatos;
- comparar características;
- calcular grau de compatibilidade;
- registrar possíveis matches;
- notificar módulos interessados;
- permitir confirmação ou recusa.

### Classes principais

`Match`, `MatchService`, `MatchController`, `MatchRepository` e `MatchObserver`.

### Diagrama de Classes

```mermaid
classDiagram
    class Match {
        +Long id
        +double score
        +StatusMatch status
        +Date dataCriacao
    }
    class Item {
        +Long id
        +String descricao
        +String cor
        +String marca
        +String localizacao
    }
    class MatchService {
        +procurarMatches(item)
        +calcularScore(itemA, itemB)
        +confirmarMatch(id)
        +recusarMatch(id)
    }
    class MatchRepository {
        +salvar(match)
        +buscarPorUsuario(id)
        +buscarPorId(id)
    }

    Item "1" --> "0..*" Match : participa
    MatchService --> MatchRepository : utiliza
    Match --> Item : relaciona
```

## 2.8 Módulo de Notificações

### Descrição

Responsável por informar os usuários sobre eventos relevantes. A entrega será realizada pelo **Firebase Cloud Messaging**.

### Funcionalidades

- enviar notificação de possível match;
- informar alterações relevantes na recuperação;
- informar eventos relacionados ao item;
- manter dados necessários para o envio;
- integrar com o FCM.

### Classes principais

`NotificacaoService`, `NotificationObserver` e `FCMClient`.

O módulo funciona como observador dos eventos de Match. O `MatchService` não precisa conhecer os detalhes de envio.

## 2.9 Módulo de Postos de Coleta

### Descrição

Representa os locais físicos onde itens encontrados podem ser entregues e posteriormente retirados pelos proprietários.

### Funcionalidades

- cadastrar posto;
- consultar postos;
- exibir localização;
- associar item ao posto;
- registrar recebimento;
- registrar retirada.

### Classes principais

`PostoColeta`, `PostoColetaService`, `PostoColetaController` e `PostoColetaRepository`.

Os itens não precisam ficar expostos fisicamente ao público no posto. O sistema utiliza os registros cadastrados para controlar o fluxo de entrega e retirada.

## 2.10 Módulo de Recompensas

### Descrição

Registra benefícios associados à contribuição de usuários que encontram e entregam itens.

### Funcionalidades

- atribuir pontos;
- consultar pontuação;
- registrar recompensa;
- registrar recebimento;
- associar recompensa a item recuperado.

### Classes principais

`Recompensa`, `Pontuacao`, `RecompensaService` e `RecompensaRepository`.

## 2.11 Módulo de Recuperação

### Descrição

Controla o processo posterior à identificação de uma possível correspondência.

### Funcionalidades

- confirmar propriedade;
- recusar correspondência;
- reservar item;
- controlar estado da recuperação;
- registrar retirada;
- registrar devolução.

### Classes principais

`Recuperacao`, `RecuperacaoService`, `MatchService` e `PostoColetaService`.

### Fluxo

```text
Possível Match
      ↓
Confirmação de propriedade
      ↓
Item reservado
      ↓
Retirada no posto
      ↓
Item devolvido
```

### Regra importante

Um item no estado `RESERVADO` não deve ser disponibilizado para uma segunda reserva concorrente.

## 2.12 Padrão de Projeto — Observer

O **Observer** será utilizado para desacoplar o reconhecimento de um match das ações que devem ocorrer como consequência desse evento.

### Motivação

Depois que um match é identificado, mais de uma ação pode ocorrer:

```text
Match identificado
       ↓
 ┌─────┴───────────┐
 ↓                 ↓
Notificação     Recompensa
 ↓                 ↓
FCM              Pontos
```

O `MatchService` não deve precisar conhecer todos os detalhes dessas ações.

### Estrutura

```mermaid
classDiagram
    class MatchObserver {
        <<interface>>
        +atualizar(evento)
    }
    class NotificationObserver {
        +atualizar(evento)
    }
    class RewardObserver {
        +atualizar(evento)
    }
    class HistoryObserver {
        +atualizar(evento)
    }
    class MatchService {
        +processarMatch()
        +notificarObservers(evento)
    }

    MatchObserver <|.. NotificationObserver
    MatchObserver <|.. RewardObserver
    MatchObserver <|.. HistoryObserver
    MatchService --> MatchObserver : notifica
```

### Funcionamento

```text
MatchService
      ↓
Evento MatchIdentificado
      ↓
 ┌──────────────┬───────────────┬──────────────┐
 ↓              ↓               ↓
Notification   Reward          History
Observer       Observer        Observer
 ↓              ↓               ↓
FCM            Pontos          Histórico
```

### Benefícios

- reduz acoplamento;
- facilita inclusão de novas reações;
- favorece separação de responsabilidades;
- facilita integrações externas;
- melhora a extensibilidade do Match.

## 2.13 Diagrama de Sequência — Identificação de Match

O cenário representa o processo em que uma pessoa registra um item encontrado (com ou sem foto) e o sistema analisa a imagem com IA, salva o item e verifica possíveis itens perdidos compatíveis.

```mermaid
sequenceDiagram
    actor Encontrador
    actor Proprietario
    participant Web as Aplicação Web
    participant API as Routes (/api/items)
    participant ItemService as item_service
    participant Vision as vision_service (Gemini)
    participant MatchService as matching_service
    participant Repo as repositories/items
    participant DB as PostgreSQL
    participant Storage as Supabase Storage
    participant Email as email_service (SMTP)

    Encontrador->>Web: Cadastra item encontrado + foto
    Web->>API: POST /api/items (multipart)
    API->>ItemService: create_item_from_form()
    ItemService->>Storage: store_item_image()
    opt GEMINI_API_KEY configurada
        ItemService->>Vision: analyze_item_image()
        Vision-->>ItemService: ai_visual (categoria, cor, marca, tags, resumo)
    end
    ItemService->>Repo: create_item() / update_item(ai_visual)
    Repo->>DB: INSERT/UPDATE items
    ItemService->>MatchService: generate_matches_for_item()
    MatchService->>MatchService: score_pair() (texto + aiVisual)

    alt Match com score >= 75%
        MatchService->>DB: upsert_match() + notificação
        MatchService->>Email: send_match_notification()
        Email-->>Proprietario: E-mail de possível correspondência
    end
```

## 2.14 Módulo de Análise Visual por IA (`vision_service.py` — US12)

### Descrição

Responsável por analisar fotografias enviadas pelos usuários usando a API multimodal do **Google Gemini Vision** (`application/services/vision_service.py`), sem dependências pesadas no servidor (requisições HTTPS via `urllib.request`).

### Como funciona na prática

1. **Preenchimento assistido no cadastro (`POST /api/vision/analyze`):**
   - No formulário `/painel/itens/novo` (com captura pela câmera ou upload de arquivo), o usuário pode clicar em **✨ Preencher campos com IA pela foto**.
   - O `vision_service.py` envia a imagem em base64 pedindo resposta estruturada em JSON (`category`, `title`, `description`, `color`, `brand`, `model`, `visualTags`, `visualSummary`).
   - Os campos sugeridos são preenchidos automaticamente no formulário para agilizar o registro.
2. **Persistência e cruzamento no matching (`item_service.py` + `matching_service.py`):**
   - Ao publicar um item com foto (quando `GEMINI_API_KEY` está ativa), o resultado estruturado fica salvo na coluna `items.ai_visual`.
   - O `score_pair()` cruza as tags e o resumo visual da foto entre dois registros (**foto × foto**, até `+14` pontos) e também compara a análise da foto com a descrição textual do outro registro (**foto × descrição**, até `+10` pontos).
3. **Baixa latência, custo zero e resiliência:**
   - Usa por padrão `gemini-3.8-flash-lite` com `thinkingBudget: 0`, `maxOutputTokens: 300` e timeout de `8s` por tentativa.
   - Em erros `404`, `429`, `503` ou timeout, tenta automaticamente modelos alternativos (e consulta `/v1beta/models` se necessário). Se a chave não estiver configurada, o sistema opera normalmente apenas com o matching determinístico.

---
