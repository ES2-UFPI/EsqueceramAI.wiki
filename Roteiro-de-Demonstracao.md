# Roteiro de Demonstração (Protótipo)

Checklist para apresentar o protótipo ao vivo. Montado para a apresentação de **24/11/2026**, com acesso pela **conta real do Arthur (ou do Cauã)** — necessário para que o **envio de e-mail** funcione de verdade — mais uma conta de **comunidade**, uma de **operador de ponto** e a de **administrador**.

- **Aplicação:** <https://esqueceramai.onrender.com>
- **Senha padrão das contas demo:** `esqueceram123`

> **Aviso de plano gratuito:** o Render Free hiberna após ~15 min de inatividade. A primeira requisição do dia leva **30–60 s**. Abra o site **antes** de começar.

---

## 0. Quais contas usar

| Papel na demo | Conta | Senha | Como entrar | Observação |
| :--- | :--- | :--- | :--- | :--- |
| **Você (apresentador)** | `rabeloarthur13@gmail.com` | `esqueceram123` | login normal **ou** botão "Arthur" em `/entrar` | É a sua conta **real**: o e-mail de match chega na sua caixa. |
| **Cauã** (se o notebook for o dele) | `martincaua443@gmail.com` | *a senha que o Cauã cadastrou* | login normal | **Não é** a senha demo — confirme com ele antes. |
| **Comunidade** (dono do item reivindicado) | `maria@ufpi.edu.br` | `esqueceram123` | login normal ou 1 clique | Tem itens e não é staff. `joao@` e `lucas@` também servem. |
| **Operador de ponto** | `operador@ufpi.edu.br` | `esqueceram123` | botão "Renata" em `/entrar` | Acesso a `/painel/operador`, `/painel/descarte`, `/painel/entregas`. |
| **Administrador** | `admin@ufpi.edu.br` | `esqueceram123` | botão "Marcos" em `/entrar` | `/painel/admin`, `/painel/admin/logs`, `/painel/admin/ia`. |

> ⚠️ **A conta de login rápido "Ana"/"Carlos" usa e-mail fictício** (`@ufpi.edu.br`), então **não recebe e-mail de verdade**. Para a parte de e-mail, use a sua conta real (Arthur/Cauã).

### Duas particularidades da sua conta que mudam o roteiro

1. **Você não pode reivindicar os próprios itens** (o sistema recusa com "Você registrou este item"). Os itens #31 e #25, que têm pergunta-chave, pertencem a **outras** contas — então a validação de posse é feita com a **conta de comunidade**, não com a sua.
2. **Ative as notificações push** uma vez na sua conta (ver seção 4) para ela aparecer no roteiro.

---

## 1. Antes da apresentação (véspera e minutos antes)

- [ ] Abrir <https://esqueceramai.onrender.com/api/health> e confirmar `{"status":"healthy"}` (acorda o serviço).
- [ ] Confirmar que **as contas que você vai usar** abrem: Arthur, Cauã (se aplicável), `maria`, `operador`, `admin`.
- [ ] Abrir as telas principais uma vez: `/itens`, `/painel`, `/painel/operador`, `/painel/descarte`, `/painel/entregas`, `/painel/matches`, `/painel/admin/logs`, `/painel/admin/ia`.
- [ ] Em `/painel/admin/ia`, confirmar que o Gemini aparece com **Sucesso** (o botão ✨ depende disso).
- [ ] Abas do navegador já abertas (uma por conta) e zoom em 100%.
- [ ] Ter uma **foto de um objeto salva** no computador e um **documento em imagem ou PDF** para a entrega.
- [ ] Ter um **CPF válido** à mão para a entrega (o sistema valida os dígitos verificadores; use um gerador de CPF de teste).
- [ ] **E-mail aberto e logado** (Gmail do Arthur, ou do Cauã) para mostrar o recebimento ao vivo.

---

## 2. Roteiro sugerido (≈10 min)

| # | História | Conta | O que mostrar | Caminho |
| :-- | :--- | :--- | :--- | :--- |
| 1 | US04 — Posse | **comunidade** (`maria`) | Detalhe confidencial oculto, pergunta-chave, contador de tentativas | `/itens/31` |
| 2 | US05 — Termo + **e-mail** | **operador** (`operador`) | Nova entrega, documento, código por e-mail (mostrar a caixa de entrada) e termo em PDF | `/painel/entregas/nova?item=33` |
| 3 | US09 — Match + **e-mail/push** | **Arthur** | Correspondência automática com % e motivos; e-mail/notificação recebidos | `/painel/matches` |
| 4 | US08 — Caducidade | **operador** | Filtros do painel e exportação CSV; workflow diário no GitHub Actions | `/painel/descarte` |
| 5 | US07 — Inventário | **operador** | Busca por código ESQ-XXXXX, máquina de estados e etiqueta imprimível | `/painel/operador` |
| 6 | US10 — Localidade | anônimo | Busca por "biblioteca" (ignora acentos) e filtro por raio | `/itens` |
| 7 | US12 / US11 — IA e Mobile | **Arthur** | Modo mobile (DevTools), "Tirar foto agora" e "✨ Preencher campos com IA pela foto" | `/painel/itens/novo` |
| 8 | Administração | **admin** | Logs/auditoria e painel de IA | `/painel/admin/logs`, `/painel/admin/ia` |

> **Antes da apresentação, teste a US05.** Ela **converte o item #33 em Entregue**, então só funciona uma vez. Ou teste com outro item e deixe o #33 para a apresentação, ou faça a demo com o item que já tiver usado.

---

## 3. Roteiros prontos por história

### US04 — Validação de posse

1. Entrar como **conta de comunidade** (`maria@ufpi.edu.br`; o item pertence ao `carlos`) e abrir **`/itens/31`** (garrafa Stanley, pergunta *"Qual é o adesivo colado na base da garrafa?"*).
2. Mostrar que o **detalhe confidencial** não aparece publicamente.
3. Errar a pergunta de propósito para exibir **"Restam 2 tentativa(s)"**.
4. Acertar a resposta e mostrar o item passando a **Reservado**.

> ⚠️ A resposta do **#31** (e do **#25** — carregador, *"Qual personagem do protetor de cabo?"*) foi definida por quem cadastrou e **não é recuperável** (fica só como hash). **Confirme antes** ou **redefina a pergunta** (seção 4). Se preferir ensaiar sem gastar as tentativas de `maria`, use `joao`/`lucas` (também comunidade).

> 💡 **A conta `ana` não serve** para isso: ela é dona do item #25 e o sistema recusa ("Você registrou este item").

### US05 — Termo de retirada (com e-mail real)

1. Entrar como **`operador`** e abrir **`/painel/entregas/nova?item=33`**.
2. Anexar o **documento** (JPG/PNG/WebP/**PDF**, até 5 MB) — mostrar a prévia.
3. Informar o **e-mail de uma caixa que você controla** (o do Arthur/Cauã ou o de um voluntário na sala). *O código vai para esse e-mail.*
4. Mostrar a tela de confirmação e, em seguida, **abrir a caixa de entrada e exibir o e-mail com o código**.
5. Digitar o código e abrir o **termo em PDF** (logomarca, CPF mascarado, código de integridade).
6. Reforçar: o CPF completo **não** é armazenado; só a máscara e o HMAC.

> O envio real por SMTP já está confirmado em produção (entregas anteriores registraram `(smtp)` e foram concluídas com o código recebido por e-mail).

### US09 — Notificação de match

1. Entrar como **Arthur** e abrir **`/painel/matches`**.
2. Mostrar as correspondências com **score e motivos** (ex.: #32 × #44, garrafa/copo Stanley, 72%).
3. Se quiser mostrar o **e-mail de match ao vivo**, cadastre um item **perdido** com as mesmas características de um item **encontrado de outra pessoa** — o e-mail chega na sua caixa. (Itens perdidos da sua conta: #29 e #30.)

> O e-mail só é disparado quando o score cruza `MATCH_NOTIFY_THRESHOLD` (padrão **75**). Para garantir o disparo, use um título/descrição muito parecidos.

### US08 — Caducidade e descarte

1. Entrar como **`operador`** e abrir **`/painel/descarte`**.
2. Mostrar os filtros e baixar o **CSV**.
3. Explicar a rotina diária (`application.jobs.stale_items`, workflow do GitHub Actions) e o critério dos 90 dias.

### US07 — Inventário do posto

1. Em **`/painel/operador`**, buscar pelo **código físico (ESQ-XXXXX)**.
2. Mostrar que a localização física é exclusiva de atendentes e a máquina de estados.
3. Abrir a **etiqueta imprimível** de um item em ponto (ex.: `/painel/itens/33/etiqueta`).

### US10 — Localidade e proximidade

1. Em **`/itens`** (sem login), buscar **"biblioteca"** e mostrar que ignora acentos.
2. Aplicar o filtro por **raio de proximidade** a partir de um ponto do campus.

### US12 / US11 — IA e mobile

1. Em **`/painel/itens/novo`** como **Arthur**, abrir o modo mobile (DevTools).
2. Mostrar o menu retrátil, o botão **"Tirar foto agora"** e o **"✨ Preencher campos com IA pela foto"**.
3. Enviar a foto salva e mostrar os campos preenchidos automaticamente.

### Administração

1. Entrar como **`admin`** e abrir **`/painel/admin/logs`** (filtros da auditoria global).
2. Abrir **`/painel/admin/ia`** (status da chave Gemini e diagnóstico).

---

## 4. Correções de última hora

### (a) Ativar notificações push na conta do Arthur

1. Logado como **Arthur**, abrir **`/painel/notificacoes`** e clicar em **"🔔 Ativar notificações no dispositivo"**.
2. Aceitar o pedido do navegador. Assim, uma notificação nova aparece na tela durante a demo.

### (b) Definir/redefinir a pergunta-chave de um item

O dono do item (ou um **admin**) pode editar em `/painel/itens/<id>/editar`:

- **Definir uma nova**: preencher **Pergunta** (mín. 10 caracteres) e **Resposta esperada** e salvar.
- **Remover**: marcar **"Remover a pergunta-chave deste registro"** e salvar — **não** preencha a resposta nesse caso.

> O item #31 (garrafa Stanley) é do `carlos`; o **admin** (`marcos`) também pode editar. O item #25 (carregador) é da `ana` e pode ser usado como alternativa. Pergunta e resposta precisam ser informadas **juntas** ao criar/alterar.

### (c) Precisa de um item em ponto para a entrega?

Se quiser usar um item **da sua conta**, vincule-o a um ponto pelo formulário de edição (`pointId` + lat/long no mapa). Pontos disponíveis: Biblioteca Central, Restaurante Universitário, Bloco de Tecnologia, Administração Central e Secretaria do DCC.

### (d) Se o e-mail não chegar

- Use **"Reenviar código"** (até 3 reenvios, intervalo de 60 s).
- Confirme que digitou um e-mail real (não `@ufpi.edu.br` fictício).
- O SMTP já foi validado em produção; se falhar, siga para a próxima tela e volte depois.

---

## 5. Plano B (rede/serviço fora)

1. **Rodar local:** `docker compose up --build` e abrir <http://localhost:10000>. O seed cria as contas demo no primeiro acesso.
2. **E-mail em modo console:** sem SMTP, o código de confirmação aparece no **log do servidor** (`EMAIL_BACKEND=console`), permitindo concluir a US05 offline.
3. **Sem Docker:** `pip install -r requirements.txt` e `python app.py` (SQLite local via `esqueceram.db`).

## 6. Mensagem de fechamento

- Relembrar entrega: **v0.2.0 (Sprint II)**, 6 histórias planejadas + US11/US12 e melhorias.
- Quality gate: `pytest` no GitHub Actions (~**88% de cobertura**), evidências por integrante na [Wiki](Planejamento-das-Iterações).
- Perguntar ao PO/professor quais melhorias fariam sentido se o produto continuasse.
- Responder no SIGAA com os links da **Release v0.2.0** e da página **Planejamento das Iterações**.

---

Voltar para [Home](Home) · Ver também [Sprint II Review](Sprint-II-Review).
