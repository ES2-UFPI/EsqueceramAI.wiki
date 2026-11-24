# Roteiro de Demonstração (Protótipo)

Checklist para apresentar o protótipo ao vivo em **24/11/2026**, utilizando as 4 contas ativas de acesso rápido (`users.demo = true` no Supabase): **Samara Feitosa** (Comunidade), **Cauã Martins** (Comunidade), **Kauan Francisco** (Operador de ponto) e **Arthur Rabelo de Carvalho** (Administrador).

- **Aplicação:** <https://esqueceramai.onrender.com>
- **Senha padrão das contas demo:** `esqueceram123`

> **Aviso de plano gratuito:** o Render Free hiberna após ~15 min de inatividade. A primeira requisição do dia leva **30–60 s**. Abra o site **antes** de começar.

---

## 0. Quais contas usar

| Papel na demo | Nome no `/entrar` | E-mail | Papel no sistema | Observação |
| :--- | :--- | :--- | :--- | :--- |
| **Comunidade (1)** | Samara Feitosa | `samarafeitosa3632@gmail.com` | `USER` | Conta real da Samara; ideal para validar posse e testar match como comunidade. |
| **Comunidade (2)** | Cauã Martins | `martincaua443@gmail.com` | `USER` | Conta real do Cauã; ideal para o outro lado (perdido/encontrado). |
| **Operador de ponto** | Kauan Francisco | `esqueceramai@gmail.com` | `OPERATOR_POST` | Acesso a `/painel/operador`, `/painel/descarte`, `/painel/entregas` (inclusive termo de retirada sem ponto). |
| **Administrador (você)** | Arthur Rabelo de Carvalho | `rabeloarthur13@gmail.com` | `ADMIN` | Conta real do Arthur (recebe e-mails de match) + acesso total a `/painel/admin`, `/painel/admin/logs` (com IP) e `/painel/admin/ia`. |

> 💡 Todas as 4 contas usam e-mails reais e aparecem automaticamente no acesso rápido de `/entrar` porque estão marcadas com `demo = true` na tabela `users`.

### Duas particularidades da sua conta que mudam o roteiro

1. **Você não pode reivindicar os próprios itens** (o sistema recusa com "Você registrou este item"). Para demonstrar a pergunta-chave (US04), use a conta **Samara Feitosa** (ou **Cauã Martins**) em um item que pertença a outro usuário.
2. **Ative as notificações push** uma vez na sua conta (ver seção 4) para ela aparecer no roteiro.

---

## 1. Antes da apresentação (véspera e minutos antes)

- [ ] Abrir <https://esqueceramai.onrender.com/api/health> e confirmar `{"status":"healthy"}` (acorda o serviço).
- [ ] Confirmar que os 4 botões aparecem em `/entrar` (**Samara Feitosa**, **Kauan Francisco**, **Arthur Rabelo de Carvalho**, **Cauã Martins**) e abrem normalmente.
- [ ] Abrir as telas principais uma vez: `/itens`, `/painel`, `/painel/operador`, `/painel/descarte`, `/painel/entregas`, `/painel/matches`, `/painel/admin/logs`, `/painel/admin/ia`.
- [ ] Em `/painel/admin/ia`, confirmar que o Gemini aparece com **Sucesso** (o botão ✨ depende disso).
- [ ] Abas do navegador já abertas (uma por conta) e zoom em 100%.
- [ ] Ter uma **foto de um objeto salva** no computador e um **documento em imagem ou PDF** para a entrega.
- [ ] Ter um **CPF válido** à mão para a entrega (o sistema valida os dígitos verificadores; use um gerador de CPF de teste).
- [ ] **E-mail aberto e logado** (Gmail do Arthur) para mostrar o recebimento ao vivo.

---

## 2. Roteiro sugerido (≈10 min)

| # | História | Conta | O que mostrar | Caminho |
| :-- | :--- | :--- | :--- | :--- |
| 1 | US12 / US11 — IA e Mobile | **Arthur** (`rabeloarthur13@gmail.com`) | Modo mobile (DevTools), "Tirar foto agora", "✨ Preencher campos com IA pela foto", formulário enxuto (local ou coordenadas), ponto de coleta + orientação apenas para encontrados e bloqueio de duplo clique com spinner | `/painel/itens/novo` |
| 2 | US09 — Match + **e-mail/push** + Chat | **Samara** (`samarafeitosa3632@gmail.com`) + **Arthur** | Samara cadastra item perdido parecido -> e-mail chega para quem perdeu; fotos lado a lado; apenas quem perdeu confirma; após confirmar, libera **chat rápido** (com notificação + e-mail só quando o outro não está lendo na hora) e unicidade entre os itens | `/painel/itens/novo`, `/painel/matches` |
| 3 | US04 — Posse e Contato | **Samara** (`samarafeitosa3632@gmail.com`) | No item criado ao vivo pelo Arthur: detalhe confidencial oculto, errar 1x a pergunta-chave (contador), acertar e exibir links diretos (`mailto:` e WhatsApp `wa.me`) | `/itens/<id>` |
| 4 | US07 — Inventário | **Kauan** (`esqueceramai@gmail.com`) | Busca por código `ESQ-XXXXX`, definição de localização física interna (sincronizada no match confirmado), máquina de estados e etiqueta imprimível | `/painel/operador` |
| 5 | US05 — Termo + **e-mail** | **Kauan** (`esqueceramai@gmail.com`) | Nova entrega com **associação automática do operador** (sem pedir matrícula manual, com ou sem ponto de coleta), documento, código por e-mail ao vivo e termo em PDF | `/painel/entregas/nova` |
| 6 | US08 — Caducidade | **Kauan** (`esqueceramai@gmail.com`) | Filtros do painel (30 dias em produção) e exportação CSV; workflow diário no GitHub Actions | `/painel/descarte` |
| 7 | US10 — Feed e Localidade | anônimo | Feed separado em **Itens perdidos** e **Itens encontrados**, busca sem acento ("biblioteca") e filtro por raio | `/itens` |
| 8 | Administração | **Arthur** (`ADMIN`) | Logs/auditoria com **IP registrado** e filtro por IP + painel de IA | `/painel/admin/logs`, `/painel/admin/ia` |

---

## 3. Roteiros prontos por história (fluxo contínuo ao vivo)

### US12 / US11 — Cadastro com IA e Mobile

1. Em **`/painel/itens/novo`** como **Arthur**, abrir o modo mobile (DevTools).
2. Mostrar o menu retrátil, o botão **"Tirar foto agora"** e o **"✨ Preencher campos com IA pela foto"**.
3. Enviar a foto salva, conferir os campos preenchidos automaticamente, definir um **detalhe confidencial** + **pergunta-chave** e publicar o item como **Encontrado**.

### US09 — Notificação de match

1. Em **`/painel/itens/novo`** como **Samara**, cadastrar um item **Perdido** com características parecidas com o item que o Arthur acabou de publicar.
2. Mostrar o **e-mail de match chegando ao vivo** com o botão **"Ver item e confirmar"**.
3. Mostrar em **`/painel/matches`** as correspondências com **score e motivos**, destacando que apenas quem perdeu vê o botão de confirmar posse (quem achou pode apenas descartar).

> O e-mail só é disparado quando o score cruza `MATCH_NOTIFY_THRESHOLD` (padrão **75**). Para garantir o disparo ao vivo, use título/categoria/cor bem parecidos.

### US04 — Validação de posse e contato direto

1. Logado como **Samara**, abrir o item **Encontrado** criado pelo Arthur no Passo 1.
2. Mostrar que o **detalhe confidencial** não aparece publicamente.
3. Errar a pergunta de propósito para exibir **"Restam 2 tentativa(s)"**.
4. Acertar a resposta, mostrar o item passando a **Reservado** e destacar os links clicáveis de **E-mail (`mailto:`)** e **WhatsApp (`wa.me`)** do responsável.

> Se quiser ensaiar antes sem gastar tentativas da **Samara**, use a conta **Cauã Martins** (`martincaua443@gmail.com`).

### US07 — Inventário do posto

1. Em **`/painel/operador`** como **Kauan Francisco** (`esqueceramai@gmail.com`), buscar pelo **código físico (ESQ-XXXXX)** do item criado.
2. Mostrar que a localização física é exclusiva de atendentes e avançar a máquina de estados.
3. Abrir a **etiqueta imprimível** do item (`/painel/itens/<id>/etiqueta`).

### US05 — Termo de retirada (com e-mail real)

1. Como **Kauan Francisco** (`OPERATOR_POST`), clicar em **"Registrar entrega (CPF e documento)"** no próprio item (ou abrir **`/painel/entregas/nova`** — funciona tanto com ponto de coleta quanto sem ponto).
2. Anexar o **documento** (JPG/PNG/WebP/**PDF**, até 5 MB) — mostrar a prévia.
3. Informar o **e-mail de uma caixa que você controla** (ex.: `rabeloarthur13@gmail.com` ou de um voluntário na sala). *O código vai para esse e-mail.*
4. Mostrar a tela de confirmação e, em seguida, **abrir a caixa de entrada e exibir o e-mail com o código**.
5. Digitar o código e abrir o **termo em PDF** (logomarca, CPF mascarado, código de integridade).
6. Reforçar: o CPF completo **não** é armazenado; só a máscara e o HMAC.

> O envio real por SMTP já está confirmado em produção (entregas anteriores registraram `(smtp)` e foram concluídas com o código recebido por e-mail).

### US08 — Caducidade e descarte

1. Entrar como **Kauan Francisco** (ou **Arthur**) e abrir **`/painel/descarte`**.
2. Mostrar os filtros e baixar o **CSV**.
3. Explicar a rotina diária (`application.jobs.stale_items`, workflow do GitHub Actions) e o critério dos 90 dias.

### US10 — Feed separado, localidade e proximidade

1. Em **`/itens`** (sem login), mostrar a separação visual entre **Itens perdidos** e **Itens encontrados** e as abas **Todos / Perdidos / Encontrados**.
2. Buscar **"biblioteca"** e mostrar que ignora acentos.
3. Aplicar o filtro por **raio de proximidade** a partir de um ponto do campus.

### Administração

1. Logado como **Arthur** (`ADMIN`), abrir **`/painel/admin/logs`** (filtros da auditoria global, incluindo **IP registrado** e busca por IP).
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

> Qualquer item criado por um usuário pode ter sua pergunta-chave editada pelo próprio dono (ou por um **admin**). Pergunta e resposta precisam ser informadas **juntas** ao criar/alterar.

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
