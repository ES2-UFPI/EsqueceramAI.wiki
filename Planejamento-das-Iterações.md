# Atalhos
- [Sprint 1](https://github.com/ES2-UFPI/EsqueceramAI/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint-1)
- [Sprint 2](https://github.com/ES2-UFPI/EsqueceramAI/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint-2)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator |
| --- | --- | --- | ---|
| 14/10/2026 | 0.1.0 | Sprint 1: Criação inicial do planejamento com as funcionalidades de Itens Perdidos e Encontrados. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 27/10/2026 | 0.1.1 | Sprint 1: Adaptação para Sprint Review 1. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 28/10/2026 | 0.1.2 | Sprint 1: Sprint Review. | [Arthur Rabelo](https://github.com/arthurabelo) |
| 29/10/2026 | 0.1.3 | Sprint 1: Sprint Retrospective. | [Arthur Rabelo](https://github.com/arthurabelo) |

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

Pontos restantes ao longo da Sprint 1 (15/10 a 27/10/2026). Total de pontos planejados: 64.

```mermaid
xychart-beta
    title "Burndown da Sprint I (pontos restantes)"
    x-axis ["15/10", "16/10", "17/10", "18/10", "19/10", "20/10", "21/10", "22/10", "23/10", "24/10", "25/10", "26/10", "27/10"]
    y-axis "Pontos" 0 --> 80
    line [64, 59.2, 54.4, 49.6, 44.8, 40, 35.2, 30.4, 25.6, 20.8, 16, 11.2, 0]
    line [64, 66, 68, 70, 72, 70, 65, 55, 45, 35, 30, 28, 28]
```

A linha contínua azul representa a linha ideal de progresso, que vai de 64 pontos em 15/10 a 0 em 27/10. A linha amarela mostra o progresso real, que reflete o aumento do escopo observado no burn-up do GitHub entre 20/10 e 22/10 (quando o número de valor de esforço abertos saltou de 14 para 43), indicando a adição de novas histórias de usuário a pedido do professor.

O gráfico reflete que o time adicionou novos pontos durante a sprint (subindo para cerca de 72 pontos estimados em 19-20/10) e que o trabalho real não foi concluído conforme o planejado. Em 27/10, restavam aproximadamente 28 pontos (cerca de 44% do total), com a sprint vencida em 2 dias e a maior parte das tarefas sendo transferida para a Sprint 2.

**Nota:** O aumento de 11 para 43 items entre 15/10 e 22/10 reflete a expansão do escopo da sprint.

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