### 1. Abertura: Planejado vs. Entregue (2 min)

Mostre a página Planejamento das Iterações (Sprint 2) na Wiki + o quadro Kanban + a Release v0.2.0:

- Planejado na Sprint 2: 113 pontos distribuídos em 6 histórias (US04, US05, US07, US08, US09, US10) + 11 pts da
US06 (infra/CI).
- Entregue: 100% do planejado concluído, além de entregas extras de valor direto ao usuário: US11 (Responsividade
Mobile), US12 (Análise visual de fotos por IA + câmera), #94 (Reorganização na raiz), #104/#107 (Upload e prévia de
PDF na entrega) e #111 (Logomarca oficial).
- Qualidade: CI no GitHub Actions rodando pytest com **~88% de cobertura** e evidências de testes registradas na Wiki
para todos os 4 integrantes.

> **Roteiro completo com checklist, plano B e correções de última hora: [Roteiro de Demonstração](Roteiro-de-Demonstracao).**

──────
### 2. Demonstração ao Vivo (do mais importante ao menos importante)

│ Contas demo (senha padrão esqueceram123), também com login de 1 clique em /entrar:
│ ana@ufpi.edu.br (perdeu o item) · carlos@ufpi.edu.br (achou o item) · operador@ufpi.edu.br (atendente)
│ admin@ufpi.edu.br (administração, logs e painel de IA)

1. US04 — Validação de Posse por Pergunta-Chave e Detalhe Oculto (30 pts)
- Valor: impede que terceiros reivindiquem objetos que não são seus.
- Como demonstrar: acesse https://esqueceramai.onrender.com/itens/31 como ana@ufpi.edu.br → mostre que o detalhe
confidencial fica oculto, erre uma resposta para mostrar o contador de tentativas (bloqueia após 3 erros) e
depois valide com a **resposta correta da pergunta-chave**.
- ⚠️ **A pergunta do item #31 é "Qual é o adesivo colado na base da garrafa?" — "UFPI" NÃO é a resposta.**
Confirme a resposta certa (ou redefina a pergunta em `/painel/itens/31/editar` como o dono `carlos`/admin) antes
da apresentação. Ver [Roteiro de Demonstração](Roteiro-de-Demonstracao#4-correções-de-última-hora-se-precisar).
2. US05 — Termo de Retirada com CPF, Documento e Código por E-mail (25 pts)
- Valor: dá respaldo legal ao posto de coleta e ao retirante na entrega presencial.
- Como demonstrar: logado como operador@ufpi.edu.br, abra https://esqueceramai.onrender.
com/painel/entregas/nova?item=33 → preencha um CPF válido, anexe uma imagem ou PDF (mostrando o doc-preview),
envie o código por e-mail, confirme na tela seguinte e abra o Termo de Entrega em PDF (logomarca, layout estilo
boleto, CPF mascarado e código HMAC de integridade).
3. US09 — Notificação Automática de Match (20 pts)
- Valor: o usuário não precisa procurar manualmente todos os dias; o sistema cruza e avisa por e-mail e na
plataforma.
- Como demonstrar: abra /painel/matches como ana@ufpi.edu.br ou carlos@ufpi.edu.br e mostre o match automático
gerado entre os itens #31 e #32, com porcentagem e motivos explicados.
4. US08 — Política de Caducidade e Descarte após 90 dias (18 pts)
- Valor: evita acúmulo físico no posto de coleta com trilha de auditoria.
- Como demonstrar: em /painel/descarte (logado como operador@ufpi.edu.br), mostre os filtros, a exportação em .
csv e o workflow agendado verificar_itens_vencidos.yml no GitHub Actions (que muda o status para
AVAILABLE_FOR_DISPOSAL e grava evento de auditoria).
5. US07 — Controle de Inventário e Localização Física no Posto (10 pts)
- Valor: permite ao atendente localizar o pacote físico em segundos na prateleira/gaveta.
- Como demonstrar: em /painel/operador, busque pelo **código físico (ESQ-XXXXX)** ou pela prateleira/gaveta, mostre que o código interno é exclusivo para atendentes, exiba a máquina de estados (Aguardando entrega ➔ Armazenado ➔ Entregue / Descartado/Doado) e abra a etiqueta imprimível em https://esqueceramai.onrender.com/painel/itens/31/etiqueta.
6. US10 — Filtros por Localidade e Proximidade (10 pts)
- Valor: facilita encontrar objetos perdidos em um prédio ou raio específico do campus.
- Como demonstrar: em /itens, filtre por localidade (ignorando acentos, ex.: biblioteca) e por raio de
proximidade.
7. US12 (Análise Visual por IA + Câmera) & US11 (Mobile + Logomarca)
- Valor: agiliza o cadastro no celular tirando a foto na hora e reforça o matching cruzando foto × foto e foto ×
descrição.
- Como demonstrar: abra /painel/itens/novo em modo mobile no DevTools (F12), mostre o menu retrátil, o botão
Tirar foto agora no topo do formulário e o botão ✨ Preencher campos com IA pela foto.

──────
### 3. Fechamento e Coleta de Feedback (PO / Professor)

- Perguntar ao professor (Product Owner) quais ajustes ou melhorias fariam sentido caso o produto continuasse (ex.:
prazo de expiração automática para itens RESERVED abandonados há mais de 90 dias, notificação push/WhatsApp além de
e-mail).
- Lembrar de responder à atividade no SIGAA/ambiente da disciplina com os dois links pedidos na Obs. 3:
1. Link da Release v0.2.0 no GitHub;
2. Link da página Planejamento-das-Iterações na Wiki.