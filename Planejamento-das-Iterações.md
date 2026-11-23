# Atalhos
- [Sprint 1](https://github.com/ES2-UFPI/EsqueceramAI/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint-1)
- [Sprint 2](https://github.com/ES2-UFPI/EsqueceramAI/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint-2)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | ---|
| 14/10/2026 | 0.0.1 | Sprint 1: Criação inicial do planejamento com as funcionalidades de Itens Perdidos e Encontrados. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 27/10/2026 | 0.0.2 | Sprint 1: Adaptação para Sprint Review 1. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 28/10/2026 | 0.0.3 | Sprint 1: Sprint Review. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 29/10/2026 | 0.1.0 | Sprint 1: Sprint Retrospective. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 04/11/2026 | 0.1.1 | Sprint 2: Planejamento da Sprint. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 08/11/2026 | 0.1.2 | Sprint 2: Adicionar issues fora do planejamento. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 08/11/2026 | 0.1.3 | Sprint 2: Definir responsáveis pelas tarefas planejadas. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 16/11/2026 | 0.1.4 | Sprint 2: Preenchimento das Histórias de Usuário implementadas. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 17/11/2026 | 0.2.0 | Sprint 2: Adição dos gráficos de Burndown/Burnup, observações e Sprint Retrospective. | [Cauã Martins](https://github.com/martincaua) |
| 23/11/2026 | 0.2.1 | Alinhamento da documentação à branch `dev` (rotas, ER, variáveis), roteiro de demonstração e correção dos testes de seed. | [Arthur Rabelo](https://github.com/arthurabelo) |

# Sprint 1

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 15/10/2026 |
| Data de Término| 27/10/2026 |
| Total de Pontos | 33 |
| Duração | 13 dias |
| Líder | [Arthur Rabelo](https://github.com/arthurabelo) |

## Papéis
| Papel | Nome |
|:---|:---|
| Product Owner|[Cauã Martins](https://github.com/martincaua) |
| Scrum Master|[Arthur Rabelo](https://github.com/arthurabelo)|
| Líder da Sprint|[Arthur Rabelo](https://github.com/arthurabelo)|
| Desenvolvedor e Revisor|[Arthur Rabelo](https://github.com/arthurabelo)|
| Desenvolvedor e Revisor|[Cauã Martins](https://github.com/martincaua) |
| Desenvolvedor e Revisor|[Kauan Saraiva](https://github.com/kauansaraivva) |
| Desenvolvedor e Revisor|[Samara Feitosa](https://github.com/SamaraFS-tech) |

## História Planejada do Sprint
| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---:|:---|:---:|
| **US06 - Configuração do Ambiente** | Configurar ambiente local de desenvolvimento com Docker Compose (backend, frontend, banco de dados). | [#18](https://github.com/ES2-UFPI/EsqueceramAI/issues/18) → [#54](https://github.com/ES2-UFPI/EsqueceramAI/issues/54) | 8 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] [#54](https://github.com/ES2-UFPI/EsqueceramAI/issues/54)</li></ul> |
| **US02 - Encontrei um item** | Criar tela de cadastro de ponto de coleta (frontend). | [#5](https://github.com/ES2-UFPI/EsqueceramAI/issues/5) → [#15](https://github.com/ES2-UFPI/EsqueceramAI/issues/15) | 5 | [Kauan Saraiva](https://github.com/kauansaraivva) <br> [Arthur Rabelo](https://github.com/arthurabelo) <br> [Cauã Martins](https://github.com/martincaua) <br> [Samara Feitosa](https://github.com/SamaraFS-tech) | <ul><li>[x] [#15](https://github.com/ES2-UFPI/EsqueceramAI/issues/15)</li></ul> |
| Perdi um item (Pendente) | Como usuário, preciso procurar meu item perdido através de descrição e/ou foto. | [#11](https://github.com/ES2-UFPI/EsqueceramAI/issues/11), [#12](https://github.com/ES2-UFPI/EsqueceramAI/issues/12) | 16 | [A Definir] | <ul><li>[ ] </li></ul> |
| Encontrei um item (Pendente) | Como usuário, preciso cadastrar um item encontrado, informando suas características, fotografias, local onde foi encontrado e ponto de coleta. | [#8](https://github.com/ES2-UFPI/EsqueceramAI/issues/8), [#9](https://github.com/ES2-UFPI/EsqueceramAI/issues/9), [#10](https://github.com/ES2-UFPI/EsqueceramAI/issues/10) | 17 | [A Definir] | <ul><li>[ ] </li></ul> |

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação | Pontuação |
|:---|:---|:---|:---|
| Arthur Rabelo | Configuração do ambiente e pipeline de CI/CD | + Alta organização e padronização do ambiente, implementando Docker Compose para garantir ambiente de desenvolvimento consistente, além de workflow de CI e tentativa de deploy automático com Render e Vercel, revisão de Pull Requests e preenchimento de tabela da reunião diária. | 1.0 |
| Cauã Martins | Revisão e qualidade de código | + Contribuição valiosa na revisão de PR, frontend e manutenção da qualidade do código. | 1.0 |
| Kauan Saraiva | Desenvolvimento Frontend | + Entrega bem-sucedida da tela de cadastro de pontos de coleta, iniciativa e colaboração. | 1.0 |
| Samara Feitosa | Desenvolvimento Backend, banco de dados e testes | + Contribuição valiosa nas camadas de serviço e testes, garantindo estabilidade e qualidade do código, além de fazer a criação do diagrama entidade relacionamento e banco de dados. | 1.0 |

## Sprint Review

### Planejado

- Implementar fluxo para quem perdeu um item (Busca).
- Implementar fluxo para quem encontrou um item (Cadastro).
- **[US04](https://github.com/ES2-UFPI/EsqueceramAI/issues/26)** - Validação de Propriedade por Pergunta de Segurança / Detalhe Oculto (implementação planejada para Sprint 2)
- **[US05](https://github.com/ES2-UFPI/EsqueceramAI/issues/32)** - Termo de Retirada com Registro de CPF e Assinatura Digital (implementação planejada para Sprint 2)
- **[US07](https://github.com/ES2-UFPI/EsqueceramAI/issues/39)** - Controle de Inventário e Localização Física no Posto de Coleta (implementação planejada para Sprint 2)
- **[US08](https://github.com/ES2-UFPI/EsqueceramAI/issues/44)** - Política de Caducidade / Descarte (implementação planejada para Sprint 2)
- **[US09](https://github.com/ES2-UFPI/EsqueceramAI/issues/49)** - Notificação Automática de Match (implementação planejada para Sprint 2)
- **[US10](https://github.com/ES2-UFPI/EsqueceramAI/issues/51)** - Filtros de pesquisa por localidade/região (implementação planejada para Sprint 2)

### Implementado

**Sprint 1**
- **[US06](https://github.com/ES2-UFPI/EsqueceramAI/issues/18)** - Configuração do Ambiente
  - [Criar ambiente local com Docker Compose](https://github.com/ES2-UFPI/EsqueceramAI/issues/54) (Milestone Sprint 1)
- **[US02](https://github.com/ES2-UFPI/EsqueceramAI/issues/5)** - Encontrei um item
  - [Criar tela de cadastro de ponto de coleta](https://github.com/ES2-UFPI/EsqueceramAI/issues/15) (Milestone Sprint 1, Frontend)
### Burndown

Pontos restantes ao longo da Sprint 1 (15/10 a 27/10/2026). Total de pontos planejados: 40. Total de pontos após adições: 74.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/daa91cd5-fc80-4ed4-8fc4-8a394f1f9135" />

A **linha contínua laranja** representa a **linha ideal de progresso**, que inicia em `40 pontos` em 15/10 e reduz linearmente até atingir `0 pontos` em 27/10. A **linha vermelha** mostra o **progresso real (Atual)**, que reflete o total de pontos que ainda restavam para o time concluir. Em 19/10, devido a um grande aumento de escopo, a estimativa total restante saltou para o pico de **74 pontos**.

O gráfico reflete que o trabalho real não foi concluído conforme o planejado devido a esse crescimento de escopo que se manteve alto. Em 27/10, ao fim do prazo original, restavam **49 pontos pendentes** (um valor superior ao planejamento ideal devido às expansões introduzidas ao longo do período), resultando em um débito técnico expressivo a ser transferido para a Sprint 2.

> 💡 **Nota:** A **linha azul clara** representa a projeção **Ideal (Real)** recalculada a partir do pico de alteração de escopo do dia 19/10, evidenciando o novo caminho teórico que o time deveria ter seguido para zerar as pendências.

---

### Burnup

**Pontos entregues vs. Escopo total ao longo da Sprint 1 (15/10 a 27/10/2026). Total de pontos alcançados no escopo máximo: 74.**

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/fa08bff6-638c-49ed-9876-ee0d0fdba442" />

A **linha laranja** representa o **escopo total acumulado (Ideal)** de resolução de issues do projeto, que começou em `0` e subiu progressivamente, alcançando o topo de **74 pontos** no dia 27/10, que seria quando todas as issues estariam concluídas. A **linha verde** mostra a **entrega real realizada pelo time (Completa)**.

O gráfico demonstra os momentos exatos em que as entregas aconteceram em relação ao crescimento do escopo:
* **Período de 15/10 a 19/10:** A entrega de pontos permaneceu zerada (`0 pts`), indicando foco em desenvolvimento interno sem fechar as primeiras histórias.
* **Dia 20/10:** Primeiro progresso computado, subindo para **6 pontos concluídos**.
* **Período de 21/10 a 25/10:** Estabilização temporária em **12 pontos concluídos**.
* **Reta final (26/10 a 27/10):** Retomada nas entregas, evoluindo para `20` e fechando a Sprint com um total de **25 pontos concluídos**.

Como o escopo final exigia a entrega de **74 pontos** e apenas **25 foram finalizados**, o time concluiu aproximadamente **33,7% do escopo total real**, gerando um débito técnico exato de **49 pontos** pendentes para a *Sprint 2*.

> ⚠️ **Nota de Alerta:** Embora o time tenha demonstrado uma evolução na entrega final (subindo de `12` para `25` pontos nos últimos dois dias), a distância para a meta total de `74 pontos` aumentou significativamente devido ao crescimento contínuo da linha de escopo.

## Sprint Retrospective

### Problemas
- Adicionamos novas histórias de usuário, conforme pedido pelo product owner (professor) mas não houve a preocupação por parte da equipe de como ficaria a parte do frontend, as telas, por isso, essa parte será remanejada para SPRINT 2.
- Replanejamento: O Sprint 1 original (#11, #12, #8, #9, #10) não foi totalmente implementado na Sprint 1. A equipe redirecionou os esforços para:
  - Configuração do ambiente (#54)
  - Cadastro de pontos de coleta (#15)
  - Preparação para próximos sprints (US04, US05, US07, US08, US09, US10)
- Devido ao replanejamento, os pontos originais da Sprint 1 serão transferidos para Sprints posteriores
- **Procrastinação da equipe.**
- **Problemas de desempenho do notebook:** O notebook do Arthur (Positivo motion gray c4128e) apresenta desempenho péssimo e trava bastante, o que dificultou significativamente o desenvolvimento e o teste das tasks. Cada ação realizada no notebook travava o processo.
- **Dificuldades de comunicação:** Ninguém falava nada no grupo do WhatsApp e na noite anterior a cada reunião diária ficávamos loucos tentando fazer alguma coisa.
- **Foco em atividades não prioritárias:** Acredito que o responsável pela incompletude fui eu (Arthur Rabelo), pois fui distraído criando novas histórias de usuário (a pedido do professor, que afirmou que haviam poucas), tentando configurar o deploy, script de CI, Docker e não fiz minha parte, que era bem mais simples. Acredito que o responsável pela incompletude fui eu, pois a Samara fez o diagrama entidade relacionamento e o banco de dados postgresql, o Cauã fez um protótipo de tela (tanto o Cauã quanto a Samara estavam dependentes de mim para saber como seria), o Kauan foi o primeiro a terminar, disse que ia fazer logo para se livrar logo no início da sprint. Eu me distraí criando novas histórias de usuário, tentando configurar o deploy, script de CI, docker e não fiz minha parte, que era bem mais simples que isso, mas eu não teria como testar, por isso insisti em fazer logo essas outras atividades.
- **Problemas de deploy:** Ao fazer merge com a dev, fui tentar fazer deploy do backend para o render e do frontend para o Vercel e como o notebook trava bastante e não sabia um caminho certo passo a passo de como fazer isso, fiquei um tempo enorme em tentativas e erros e não deu tempo acabar para passar para as histórias de usuário que fiquei responsável, que foi criar endpoints para fazer get nos itens cadastrados e fazer post para cadastrar novo item.
- **Histórias de usuário não entregues:** A grande maioria das tasks (issues) ficarão para sprint 2.
- **Feedback do professor:** O professor deu feedback no início da sprint dizendo que tinha poucas histórias de usuário, então eu, Arthur Rabelo, fiz novas histórias de usuário mas atribui para SPRINT 2, apenas a parte dos postos de coleta que deixei na Sprint 1 e deixei o Kauan responsável, já que ele deu essa ideia. Mesmo o professor dizendo que tinha pouca coisa para fazer, não consegui entregar a tempo.

### Ações
- Continuar com os issues planejados para a Sprint 2
- Finalizar o escopo do Sprint 1 com o restante dos itens originais (#11, #12, #8, #9, #10) assim que possível
- Garantir entrega completa do MVP da base de objetos perdidos/encontrados
- Implementar tarefas épicas de Sprint 2 como planejado
- Priorizar a finalização da próxima sprint o mais breve possível para evitar estresse excessivo da equipe às vésperas da Sprint Review.

# Sprint 2

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 05/11/2026 |
| Data de Término| 17/11/2026 |
| Total de Pontos | 113 |
| Duração | 11 dias |
| Líder | [Cauã Martins](https://github.com/martincaua) |

## Papéis
| Papel | Nome |
|:---|:---|
| Product Owner|[Arthur Rabelo](https://github.com/arthurabelo) |
| Scrum Master|[Cauã Martins](https://github.com/martincaua)|
| Líder da Sprint|[Cauã Martins](https://github.com/martincaua)|
| Desenvolvedor e Revisor|[Arthur Rabelo](https://github.com/arthurabelo)|
| Desenvolvedor e Revisor|[Cauã Martins](https://github.com/martincaua) |
| Desenvolvedor e Revisor|[Kauan Saraiva](https://github.com/kauansaraivva) |
| Desenvolvedor e Revisor|[Samara Feitosa](https://github.com/SamaraFS-tech) |



## História Planejada do Sprint
| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---:|:---|:---:|
| US04 - Validação de Propriedade por Pergunta de Segurança / Detalhe Oculto [#26](https://github.com/ES2-UFPI/EsqueceramAI/issues/26) | validar a posse do objeto antes da liberação | [#27](https://github.com/ES2-UFPI/EsqueceramAI/issues/27)(7), [#28](https://github.com/ES2-UFPI/EsqueceramAI/issues/28)(5), [#29](https://github.com/ES2-UFPI/EsqueceramAI/issues/29)(5), [#30](https://github.com/ES2-UFPI/EsqueceramAI/issues/30)(7), [#31](https://github.com/ES2-UFPI/EsqueceramAI/issues/31)(6) | 30 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| US05 - Termo de Retirada com Registro de CPF e Assinatura Digital [#32](https://github.com/ES2-UFPI/EsqueceramAI/issues/32) | Deve ser possível registrar a entrega do objeto com o CPF e documento com foto do retirante para ter respaldo legal caso o item seja contestado posteriormente. | [#33](https://github.com/ES2-UFPI/EsqueceramAI/issues/33)(5), [#34](https://github.com/ES2-UFPI/EsqueceramAI/issues/34)(4), [#35](https://github.com/ES2-UFPI/EsqueceramAI/issues/35)(5), [#36](https://github.com/ES2-UFPI/EsqueceramAI/issues/36)(6), [#37](https://github.com/ES2-UFPI/EsqueceramAI/issues/37)(3), [#38](https://github.com/ES2-UFPI/EsqueceramAI/issues/38)(2) | 25 | [Cauã Martins](https://github.com/martincaua) [Samara](https://github.com/SamaraFS-tech) | <ul><li>[x] </li></ul> |
| # US07 - Controle de Inventário e Localização Física no Posto de Coleta [#39](https://github.com/ES2-UFPI/EsqueceramAI/issues/39) | Como funcionário do posto de coleta, quero atribuir um código de prateleira/gaveta ao item cadastrado para encontrá-lo rapidamente quando o dono vier retirar. | [#40](https://github.com/ES2-UFPI/EsqueceramAI/issues/40)(2), [#41](https://github.com/ES2-UFPI/EsqueceramAI/issues/41)(3), [#42](https://github.com/ES2-UFPI/EsqueceramAI/issues/42)(2), [#43](https://github.com/ES2-UFPI/EsqueceramAI/issues/43)(3) | 10 | [Kauan Saraiva](https://github.com/kauansaraivva) | <ul><li>[x] </li></ul> |
| # US08 - Política de Caducidade / Descarte [#44](https://github.com/ES2-UFPI/EsqueceramAI/issues/44) | Como administrador do sistema, quero que itens armazenados há mais de 90 dias sem reivindicação mudem o status para "Disponível para doação/descarte" para liberar espaço físico no posto de coleta. | [#45](https://github.com/ES2-UFPI/EsqueceramAI/issues/45)(6), [#46](https://github.com/ES2-UFPI/EsqueceramAI/issues/46)(4), [#47](https://github.com/ES2-UFPI/EsqueceramAI/issues/47)(4), [#48](https://github.com/ES2-UFPI/EsqueceramAI/issues/48)(4) | 18 | [Samara](https://github.com/SamaraFS-tech) | <ul><li>[x] </li></ul> |
| # US09 - Notificação Automática de Match [#49](https://github.com/ES2-UFPI/EsqueceramAI/issues/49) | Como usuário que perdeu um item, quero receber uma notificação (por e-mail ou WhatsApp) assim que o algoritmo identificar alta similaridade entre o meu relato e um item recém-cadastrado, para que eu não precise checar o app manualmente todo dia. | [#50](https://github.com/ES2-UFPI/EsqueceramAI/issues/50)(20) | 20 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| # US10 - Filtros de pesquisa por localidade/região [#51](https://github.com/ES2-UFPI/EsqueceramAI/issues/51) | Como usuário que perdeu um objeto e tem certa noção de onde perdeu, quero filtrar e priorizar resultados com base na localidade para encontrar mais facilmente os registros de objetos perdidos que correspondem à região onde acredito tê-lo perdido. | [#52](https://github.com/ES2-UFPI/EsqueceramAI/issues/52)(4), [#53](https://github.com/ES2-UFPI/EsqueceramAI/issues/53)(6) | 10 | [Samara](https://github.com/SamaraFS-tech) | <ul><li>[x] </li></ul> |
| **Total** | | | **113** |

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação | Pontuação |
|:---|:---|:---|:---|
| Arthur Rabelo | US04, US09, US11, US12, CI/CD, deploy Render/Supabase e revisão de PRs | + Consolidou o núcleo da aplicação, validação de posse, notificações de match por e-mail, responsividade mobile, upload PDF e prévia responsiva na entrega, logomarca, termo em PDF personalizado, análise visual de fotos por IA (US12) e revisão contínua das entregas. | 1.0 |
| Cauã Martins | Liderança da Sprint 2 e US05 (Termo de Retirada) | + Implementou o módulo completo de entrega com CPF mascarado, upload de documento, código de confirmação e geração de termo em PDF com testes. | 1.0 |
| Kauan Saraiva | US07 (Controle de Inventário e Localização Física) | + Entregou controle de localização física restrito a atendentes, busca rápida no painel do posto, etiqueta visual/imprimível e máquina de estados com testes. | 1.0 |
| Samara Feitosa | US08 (Caducidade/Descarte) e US10 (Filtros de Localidade) | + Entregou filtros por localidade/proximidade, rotina diária agendada de 90 dias, painel/CSV de descarte e atualização automática com auditoria e testes. | 1.0 |

## Evidências de Testes por Integrante (CI + `pytest`)

| Integrante | Issue / História | Evidência de testes no repositório |
| :--- | :--- | :--- |
| [Arthur Rabelo](https://github.com/arthurabelo) | US04 (#27–#31), US09 (#49), US12 (#115), Upload PDF / Prévia (#104, #107), Termo PDF (#35) | `tests/application/test_claim_secret.py`, `tests/application/test_matching_notifications.py`, `tests/application/test_vision_matching.py`, `tests/application/test_delivery_documents.py`, `tests/application/test_delivery_web.py`, `tests/application/test_delivery_receipt.py` |
| [Cauã Martins](https://github.com/martincaua) | US05 (#32–#38) | `tests/application/test_delivery_documents.py`, `tests/application/test_delivery_service.py`, `tests/application/test_delivery_persistence.py` |
| [Samara Feitosa](https://github.com/SamaraFS-tech) | US08 (#45–#48), US10 (#52–#53) | `tests/application/test_retention_service.py`, `tests/application/test_stale_items_audit.py` |
| [Kauan Saraiva](https://github.com/kauansaraivva) | US07 (#39–#43) | `tests/application/test_inventory_control.py` |

## Sprint Review

### Planejado

- Entregar validação de posse (US04), termo de retirada com CPF e documento (US05), controle de inventário no posto (US07), política de caducidade de 90 dias (US08), notificação automática de match (US09) e filtros por localidade/proximidade (US10).

### Implementado
| Backlog Item | Atividade | Issues | Pontos | Responsável | Finalizada |
|:---|:---|:---|:---:|:---|:---:|
| US06 - Configuração do Ambiente [#18](https://github.com/ES2-UFPI/EsqueceramAI/issues/18) | Estruturar o projeto, CI e ambiente gratuito em produção (Render + Supabase). | [#65](https://github.com/ES2-UFPI/EsqueceramAI/issues/65)(10), [#71](https://github.com/ES2-UFPI/EsqueceramAI/issues/71)(1) | 11 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| US04 - Validação de Propriedade [#26](https://github.com/ES2-UFPI/EsqueceramAI/issues/26) | Detalhe confidencial, pergunta-chave, validação da resposta e bloqueio após 3 erros. | [#27](https://github.com/ES2-UFPI/EsqueceramAI/issues/27)(7), [#28](https://github.com/ES2-UFPI/EsqueceramAI/issues/28)(5), [#29](https://github.com/ES2-UFPI/EsqueceramAI/issues/29)(5), [#30](https://github.com/ES2-UFPI/EsqueceramAI/issues/30)(7), [#31](https://github.com/ES2-UFPI/EsqueceramAI/issues/31)(6) | 30 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| US05 - Termo de Retirada [#32](https://github.com/ES2-UFPI/EsqueceramAI/issues/32) | Checkout do atendente, CPF mascarado, upload de documento (imagem/PDF), código por e-mail e termo PDF com logomarca. | [#33](https://github.com/ES2-UFPI/EsqueceramAI/issues/33)(5), [#34](https://github.com/ES2-UFPI/EsqueceramAI/issues/34)(4), [#35](https://github.com/ES2-UFPI/EsqueceramAI/issues/35)(5), [#36](https://github.com/ES2-UFPI/EsqueceramAI/issues/36)(6), [#37](https://github.com/ES2-UFPI/EsqueceramAI/issues/37)(3), [#38](https://github.com/ES2-UFPI/EsqueceramAI/issues/38)(2) | 25 | [Cauã Martins](https://github.com/martincaua) <br> [Samara Feitosa](https://github.com/SamaraFS-tech) | <ul><li>[x] </li></ul> |
| US07 - Controle de Inventário [#39](https://github.com/ES2-UFPI/EsqueceramAI/issues/39) | Localização física exclusiva para atendentes, busca rápida no posto, etiqueta imprimível e máquina de estados. | [#40](https://github.com/ES2-UFPI/EsqueceramAI/issues/40)(2), [#41](https://github.com/ES2-UFPI/EsqueceramAI/issues/41)(3), [#42](https://github.com/ES2-UFPI/EsqueceramAI/issues/42)(2), [#43](https://github.com/ES2-UFPI/EsqueceramAI/issues/43)(3) | 10 | [Kauan Saraiva](https://github.com/kauansaraivva) | <ul><li>[x] </li></ul> |
| US08 - Caducidade e Descarte [#44](https://github.com/ES2-UFPI/EsqueceramAI/issues/44) | Rotina diária (90 dias), painel/CSV de descarte, atualização automática para `AVAILABLE_FOR_DISPOSAL` e auditoria. | [#45](https://github.com/ES2-UFPI/EsqueceramAI/issues/45)(6), [#46](https://github.com/ES2-UFPI/EsqueceramAI/issues/46)(4), [#47](https://github.com/ES2-UFPI/EsqueceramAI/issues/47)(4), [#48](https://github.com/ES2-UFPI/EsqueceramAI/issues/48)(4) | 18 | [Samara Feitosa](https://github.com/SamaraFS-tech) | <ul><li>[x] </li></ul> |
| US09 - Notificação de Match [#49](https://github.com/ES2-UFPI/EsqueceramAI/issues/49) | Comparação automática entre perdidos e encontrados e envio idempotente de notificações e e-mail. | [#50](https://github.com/ES2-UFPI/EsqueceramAI/issues/50)(20) | 20 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| US10 - Filtros por Localidade [#51](https://github.com/ES2-UFPI/EsqueceramAI/issues/51) | Busca por localidade sem acento e filtro geográfico por raio/proximidade. | [#52](https://github.com/ES2-UFPI/EsqueceramAI/issues/52)(4), [#53](https://github.com/ES2-UFPI/EsqueceramAI/issues/53)(6) | 10 | [Samara Feitosa](https://github.com/SamaraFS-tech) | <ul><li>[x] </li></ul> |
| US11 - Responsividade Mobile [#95](https://github.com/ES2-UFPI/EsqueceramAI/issues/95) | Adaptação completa das telas, menu retrátil e cards para dispositivos móveis. | [#95](https://github.com/ES2-UFPI/EsqueceramAI/issues/95) | — | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| US12 - Análise Visual por IA [#115](https://github.com/ES2-UFPI/EsqueceramAI/issues/115) | Análise de fotos via Gemini Vision para preencher campos no cadastro e reforçar o cruzamento no matching. | [#115](https://github.com/ES2-UFPI/EsqueceramAI/issues/115) | 15 | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| Reorganização, Uploads, Identidade Visual e Docs | Limpeza de legado (#94), PDF na entrega (#104), prévia responsiva (#107), ajuste de docs/.env (#109) e logomarca (#111). | [#94](https://github.com/ES2-UFPI/EsqueceramAI/issues/94), [#104](https://github.com/ES2-UFPI/EsqueceramAI/issues/104), [#107](https://github.com/ES2-UFPI/EsqueceramAI/issues/107), [#109](https://github.com/ES2-UFPI/EsqueceramAI/issues/109), [#111](https://github.com/ES2-UFPI/EsqueceramAI/issues/111) | — | [Arthur Rabelo](https://github.com/arthurabelo) | <ul><li>[x] </li></ul> |
| **Total** | | | **124** |
### Burndown

Pontos restantes ao longo da Sprint 2 (05/11 a 17/11/2026). Total de pontos planejados: **113**. Total após adições de escopo: **124** (e inclusão da US12).

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d6c22cf3-0991-4ebc-970f-de1043a3ee5c" />

A **linha ideal** parte de `113 pontos` em `05/11` e decresce linearmente até `0` em `17/11`. A **linha de progresso real (Atual)** mostra um aumento inicial para `124 pontos` em `06/11` devido ao acréscimo de escopo da sprint. Até a 2ª reunião (`10/11`), o ritmo esteve atrás do ideal (`92 pontos` restantes contra `66` esperados), mas entre `10/11` e `12/11` a equipe realizou uma força-tarefa que reduziu o restante de `92` para `28 pontos` — passando **abaixo da linha ideal** (`47 pontos`). A partir de `14/11` (`18 pontos`) e `15/11` (`10 pontos`), o time manteve o ritmo até **zerar as pendências em `16/11`**, um dia antes da entrega oficial em `17/11`.

---

### Burnup

Pontos entregues vs. escopo total ao longo da Sprint 2 (05/11 a 17/11/2026).

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/fc896444-3c18-403a-a7f7-4c82ea51a179" />

O gráfico de **Burnup** evidencia a relação entre o crescimento do escopo durante a iteração e o ritmo de entregas concluídas:
* **05/11 a 09/11:** período de desenvolvimento base e ajustes iniciais de infraestrutura, com poucas entregas fechadas e aumento de escopo em `06/11`.
* **10/11 a 12/11:** forte aceleração nas entregas após a 2ª reunião, consolidando US04, US05, US09 e US10 na `dev`.
* **14/11 a 16/11:** conclusão da US08 (caducidade e descarte), reorganização do repositório (`#94`), responsividade mobile (`#95`), US07 (inventário no posto) e US12 (análise visual por IA), igualando a curva de entrega à linha de escopo total em `16/11` (100% entregue).

## Sprint Retrospective

### Problemas
- **Concentração de esforço na reta final:** demandas paralelas de outras disciplinas e compromissos externos fizeram com que grande parte das implementações e merges se concentrasse entre `10/11` e `16/11` (muitas vezes no período da madrugada).
- **Conflitos por reorganização tardia:** a unificação da estrutura na raiz (`#94`), embora necessária para eliminar código legado, gerou conflitos em branches abertas e exigiu retrabalho de sincronização.
- **Restrições de serviços gratuitos em produção:** o bloqueio das portas SMTP padrão (`25`, `465` e `587`) no Render gratuito e a descontinuação/instabilidade de modelos na API gratuita do Gemini exigiram ajustes e fallbacks de última hora.
- **Comunicação assíncrona irregular:** dificuldade de retorno rápido de parte da equipe durante o fechamento das últimas PRs.

### Ações
- **Unificação e limpeza arquitetural:** consolidação do projeto em um monólito modular único na raiz (`app.py` + `application/`), eliminando ambiguidade entre pastas antigas.
- **Qualidade e CI contínuo:** suíte automatizada com `pytest` no GitHub Actions cobrindo regras críticas de negócio, segurança e API (~88% de cobertura), com evidências registradas para todos os integrantes.
- **Resiliência em integrações externas:** adoção de SMTP na porta `2525` (Brevo), fallback `DATABASE` para imagens caso o Storage não esteja configurado e fallback automático com `thinkingBudget: 0` no `vision_service.py`.
- **Documentação viva na Wiki:** atualização completa dos diagramas, padrões de projeto, regras de status/caducidade e variáveis de produção antes da apresentação de `17/11/2026`.