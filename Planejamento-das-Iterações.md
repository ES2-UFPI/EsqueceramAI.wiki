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
| Perdi um item | Como usuário, preciso procurar meu item perdido através de descrição e/ou foto. | [#11](https://github.com/ES2-UFPI/EsqueceramAI/issues/11), [#12](https://github.com/ES2-UFPI/EsqueceramAI/issues/12) | 16 | [A Definir] | <ul><li>[ ] </li></ul> |
| Encontrei um item | Como usuário, preciso cadastrar um item encontrado, informando suas características, fotografias, local onde foi encontrado e ponto de coleta. | [#8](https://github.com/ES2-UFPI/EsqueceramAI/issues/8), [#9](https://github.com/ES2-UFPI/EsqueceramAI/issues/9), [#10](https://github.com/ES2-UFPI/EsqueceramAI/issues/10) | 17 | [A Definir] | <ul><li>[ ] </li></ul> |

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação |
|:---|:---|:---|
| Arthur Rabelo | ... | ... |
| Cauã Martins | ... | ... |
| Kauan Saraiva | ... | ... |
| Samara Feitosa | ... | ... |

## Sprint Review

### Planejado

- Implementar fluxo para quem perdeu um item (Busca).
- Implementar fluxo para quem encontrou um item (Cadastro).
- **[:heavy_check: US04](https://github.com/ES2-UFPI/EsqueceramAI/issues/26)** - Validação de Propriedade por Pergunta de Segurança / Detalhe Oculto (implementação planejada para Sprint 2)
- **[:heavy_check: US05](https://github.com/ES2-UFPI/EsqueceramAI/issues/32)** - Termo de Retirada com Registro de CPF e Assinatura Digital (implementação planejada para Sprint 2)
- **[:heavy_check: US07](https://github.com/ES2-UFPI/EsqueceramAI/issues/39)** - Controle de Inventário e Localização Física no Posto de Coleta (implementação planejada para Sprint 2)
- **[:heavy_check: US08](https://github.com/ES2-UFPI/EsqueceramAI/issues/44)** - Política de Caducidade / Descarte (implementação planejada para Sprint 2)
- **[:heavy_check: US09](https://github.com/ES2-UFPI/EsqueceramAI/issues/49)** - Notificação Automática de Match (implementação planejada para Sprint 2)
- **[:heavy_check: US10](https://github.com/ES2-UFPI/EsqueceramAI/issues/51)** - Filtros de pesquisa por localidade/região (implementação planejada para Sprint 2)

### Implementado

**Sprint 1**
- **[:heavy_check: US06](https://github.com/ES2-UFPI/EsqueceramAI/issues/18)** - Configuração do Ambiente
  - [:heavy_check: Criar ambiente local com Docker Compose](https://github.com/ES2-UFPI/EsqueceramAI/issues/54) (Milestone Sprint 1)
- **[:heavy_check: US02](https://github.com/ES2-UFPI/EsqueceramAI/issues/5)** - Encontrei um item
  - [:heavy_check: Criar tela de cadastro de ponto de coleta](https://github.com/ES2-UFPI/EsqueceramAI/issues/15) (Milestone Sprint 1, Frontend)

## Sprint Retrospective

### Problemas

- Replanejamento: O Sprint 1 original (#11, #12, #8, #9, #10) não foi totalmente implementado na Sprint 1. A equipe redirecionou os esforços para:
  - Configuração do ambiente (#54)
  - Cadastro de pontos de coleta (#15)
  - Preparação para próximos epics (US04, US05, US07, US08, US09, US10)
- Devido ao replanejamento, os pontos originais da Sprint 1 não foram transferidos para Sprints posteriores

### Ações

- Continuar com os epics planejados para a Sprint 2
- Finalizar o escopo do Sprint 1 com o restante dos itens originais (#11, #12, #8, #9, #10) assim que possível
- Garantir entrega completa do MVP da base de objetos perdidos/encontrados
- Implementar tarefas épicas de Sprint 2 como planejado