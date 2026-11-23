# Roteiro de Demonstração (Protótipo)

Checklist para apresentar o protótipo ao vivo. Cobre o roteiro da [Sprint II](Sprint-II-Review), a preparação da véspera e um plano B caso algo falhe.

- **Aplicação:** <https://esqueceramai.onrender.com>
- **Senha padrão das contas demo:** `esqueceram123`
- **Acesso em 1 clique:** na tela `/entrar`, botão "Testar sem cadastro" (`arthur`, `ana`, `carlos`, `renata`, `marcos`).

> **Aviso de plano gratuito:** o Render Free hiberna após ~15 min de inatividade. A primeira requisição do dia pode levar **30–60 s**. Abra o site **antes** de começar a gravar/apresentar.

---

## 1. Antes da apresentação (véspera e minutos antes)

- [ ] Abrir <https://esqueceramai.onrender.com/api/health> e confirmar `{"status":"healthy"}` (acorda o serviço).
- [ ] Confirmar que os 5 logins de 1 clique abrem a conta certa.
- [ ] Testar as telas: `/itens`, `/painel`, `/painel/operador`, `/painel/descarte`, `/painel/entregas`, `/painel/matches`, `/painel/admin/logs`, `/painel/admin/ia`.
- [ ] Confirmar que o painel `/painel/admin/ia` mostra a chave do Gemini como **configurada** (senão o botão ✨ Preencher com IA não funciona).
- [ ] Abas do navegador já abertas (uma por conta/persona) e zoom em 100%.
- [ ] Ter uma foto de um objeto **salva no computador** para o teste da câmera/IA.

## 2. Roteiro sugerido (≈10 min)

| # | História | Persona | O que mostrar | Caminho |
| :-- | :--- | :--- | :--- | :--- |
| 1 | US04 — Posse | `ana` | Detalhe confidencial oculto, pergunta-chave, contador de tentativas (bloqueia em 3) | `/itens/31` |
| 2 | US05 — Termo | `renata` | Nova entrega com CPF + documento (PDF/imagem), código por e-mail, termo em PDF | `/painel/entregas/nova?item=33` |
| 3 | US09 — Match | `ana` / `carlos` | Correspondência automática entre os itens #31 e #32 com % e motivos | `/painel/matches` |
| 4 | US08 — Caducidade | `renata` | Filtros do painel e exportação CSV; workflow diário no GitHub Actions | `/painel/descarte` |
| 5 | US07 — Inventário | `renata` | Busca por prateleira, código ESQ-XXXXX e etiqueta imprimível | `/painel/operador`, `/painel/itens/31/etiqueta` |
| 6 | US10 — Localidade | anônimo | Busca por "biblioteca" (ignora acentos) e filtro por raio | `/itens` |
| 7 | US12 / US11 — IA e Mobile | `carlos` | Modo mobile (DevTools), "Tirar foto agora" e "✨ Preencher campos com IA pela foto" | `/painel/itens/novo` |

## 3. Roteiros prontos por história

### US04 — Validação de posse

1. Entrar como **`ana`** e abrir `/itens/31`.
2. Mostrar que o **detalhe confidencial** não aparece publicamente.
3. Errar a pergunta de propósito para exibir "Restam 2 tentativa(s)".
4. Acertar a resposta e mostrar o item passando a **Reservado**.

> ⚠️ **Atenção:** o item **#31** foi criado manualmente em produção e a pergunta dele é
> *"Qual é o adesivo colado na base da garrafa?"*. **"UFPI" não é a resposta.** Antes da
> apresentação, **confirme a resposta certa** ou **redefina a pergunta** (ver seção 4).
> Cada erro consome uma das 3 tentativas de `ana` — ensaie com outra conta se possível.

### US05 — Termo de retirada

1. Entrar como **`renata`** (atendente) e abrir `/painel/entregas/nova?item=33`.
2. Preencher um **CPF válido** (use um gerador de CPF para teste) e anexar imagem ou PDF do documento.
3. Mostrar a prévia do documento e o envio do **código de 6 dígitos por e-mail**.
4. Confirmar o código e abrir o **termo em PDF** (logomarca, CPF mascarado, código de integridade).
5. Reforçar: o CPF completo **não** é armazenado, só a máscara e o HMAC.

### US09 — Notificação de match

1. Entrar como **`ana`** e abrir `/painel/matches`.
2. Mostrar o match entre **#31 (garrafa Stanley, encontrada)** e **#32 (garrafa Stanley, perdida)** com score e motivos.
3. Se possível, mostrar o e-mail/notificação interna geradas.

### US08 — Caducidade e descarte

1. Entrar como **`renata`** e abrir `/painel/descarte`.
2. Mostrar os filtros e baixar o **CSV**.
3. Explicar a rotina diária (`application.jobs.stale_items`, workflow do GitHub Actions) e o critério dos 90 dias.

### US07 — Inventário do posto

1. Em `/painel/operador`, buscar por **"Prateleira"**.
2. Mostrar o código interno **ESQ-XXXXX** (exclusivo de atendentes) e a máquina de estados.
3. Abrir a **etiqueta imprimível** em `/painel/itens/31/etiqueta`.

### US10 — Localidade e proximidade

1. Em `/itens` (sem login), buscar **"biblioteca"** e mostrar que ignora acentos.
2. Aplicar o filtro por **raio de proximidade** a partir de um ponto do campus.

### US12 / US11 — IA e mobile

1. Em `/painel/itens/novo` como **`carlos`**, abrir o modo mobile (DevTools).
2. Mostrar o menu retrátil, o botão **"Tirar foto agora"** e o **"✨ Preencher campos com IA pela foto"**.
3. Enviar a foto salva e mostrar os campos preenchidos automaticamente.

## 4. Correções de última hora (se precisar)

### Redefinir a pergunta-chave do item #31

O dono do item é a conta **`carlos`** (e o `admin` também pode editar). Pela tela de edição, é possível **remover** a pergunta (checkbox "Remover a pergunta-chave") ou **definir uma nova pergunta e resposta** — o formulário de edição aceita `secretQuestion`/`secretAnswer`.

1. Entrar como **`carlos`** (ou `marcos`/admin) e abrir `/painel/itens/31/editar`.
2. No bloco de pergunta-chave, preencher uma nova **Pergunta** e **Resposta** (ou remover a pergunta).
3. Salvar. Ensaie a resposta antes da apresentação.

> Se as 3 tentativas de `ana` já tiverem sido consumidas nos ensaios, use **outra conta** (ex.: `arthur`) para demonstrar a reivindicação, ou apague a reivindicação pelo banco — não há botão de "reset" na interface.

### Se o e-mail não chegar (US05)

- O código sai por SMTP (Brevo :2525). Se o e-mail demorar, o atendente pode usar **"Reenviar"** (limite de 3 reenvios / 60 s).
- Confira em `/painel/admin/ia` / logs se as variáveis `SMTP_*` estão configuradas.

### Se a IA não responder

- O botão ✨ depende de `GEMINI_API_KEY`. Em falha, o sistema continua funcionando sem IA (matching apenas determinístico). Não insista na demonstração da IA se der erro; siga para a próxima tela.

## 5. Plano B (rede/serviço fora)

1. **Rodar local:** `docker compose up --build` e abrir <http://localhost:10000>. O banco sobe com o schema e o seed cria as contas demo no primeiro acesso.
2. **Modo console de e-mail:** sem SMTP, o código de confirmação aparece no **log do servidor** (`EMAIL_BACKEND=console`), permitindo concluir a US05 offline.
3. **Sem Docker:** `pip install -r requirements.txt` e `python app.py` (SQLite local via `esqueceram.db`).

## 6. Mensagem de fechamento

- Relembrar entrega: **v0.2.0 (Sprint II)**, 6 histórias planejadas + US11/US12 e melhorias.
- Quality gate: suíte `pytest` no GitHub Actions (**~88% de cobertura**), evidências por integrante na [Wiki](Planejamento-das-Iterações).
- Perguntar ao PO/professor quais melhorias fariam sentido se o produto continuasse.
- Responder no SIGAA com os links da **Release v0.2.0** e da página **Planejamento das Iterações**.

---

Voltar para [Home](Home) · Ver também [Sprint II Review](Sprint-II-Review).
