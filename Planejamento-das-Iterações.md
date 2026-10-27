# Atalhos
- [Sprint 1](https://github.com/ES2-UFPI/EsqueceramAI/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint-1)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | ---|
| 14/10/2026 | 0.1.0 | Sprint 1: Criação inicial do planejamento com as funcionalidades de Itens Perdidos e Encontrados. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 27/10/2026 | 0.1.1 | Sprint 1: Adaptação para Sprint Review 1. | [Arthur Rabelo](https://github.com/arthurabelo) |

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
| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| Arthur Rabelo | Configuração do ambiente e pipeline de CI/CD | + Alta organização e padronização do ambiente, implementando Docker Compose para garantir ambiente de desenvolvimento consistente, além de workflow de CI e tentativa de deploy automático com Render e Vercel, revisão de Pull Requests e preenchimento de tabela da reunião diária. |
| Cauã Martins | Revisão e qualidade de código | + Contribuição valiosa na revisão de PR, frontend e manutenção da qualidade do código. |
| Kauan Saraiva | Desenvolvimento Frontend | + Entrega bem-sucedida da tela de cadastro de pontos de coleta, iniciativa e colaboração. |
| Samara Feitosa | Desenvolvimento Backend, banco de dados e testes | + Contribuição valiosa nas camadas de serviço e testes, garantindo estabilidade e qualidade do código, além de fazer a criação do diagrama entidade relacionamento e banco de dados. |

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

## Sprint Retrospective

### Problemas
- Adicionamos novas histórias de usuário, conforme pedido pelo product owner (professor) mas não houve a preocupação por parte da equipe de como ficaria a parte do frontend, as telas, por isso, essa parte será remanejada para SPRINT 2.
- Replanejamento: O Sprint 1 original (#11, #12, #8, #9, #10) não foi totalmente implementado na Sprint 1. A equipe redirecionou os esforços para:
  - Configuração do ambiente (#54)
  - Cadastro de pontos de coleta (#15)
  - Preparação para próximos sprints (US04, US05, US07, US08, US09, US10)
- Devido ao replanejamento, os pontos originais da Sprint 1 serão transferidos para Sprints posteriores
- **Procrastinação da equipe.**

### Ações

- Continuar com os issues planejados para a Sprint 2
- Finalizar o escopo do Sprint 1 com o restante dos itens originais (#11, #12, #8, #9, #10) assim que possível
- Garantir entrega completa do MVP da base de objetos perdidos/encontrados
- Implementar tarefas épicas de Sprint 2 como planejado
- Priorizar a finalização da próxima sprint o mais breve possível para evitar estresse excessivo da equipe às vésperas da Sprint Review.