# 7. API — Visão Arquitetural

Documentação alinhada às rotas reais implementadas em `application/api/routes.py`, `application/api/mvp.py` e `application/delivery/api.py`. Requisições sem arquivo usam `application/json`; uploads usam `multipart/form-data`.

## Saúde e Autenticação (`/api`)

```text
GET  /api/health
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
PUT  /api/auth/profile
PUT  /api/auth/password
```

## Itens, Imagens e Inventário do Posto (`/api`)

```text
GET    /api/items                      # busca textual, categoria, tipo, status, raio/localidade
POST   /api/items                      # multipart/form-data (com foto opcional)
GET    /api/items/<id>                 # detalhe do item (oculta detalhe confidencial e local físico p/ não-staff)
PATCH  /api/items/<id>                 # edição ou mudança de status
DELETE /api/items/<id>
PATCH  /api/items/<id>/inventory       # exclusivo para atendentes/admin: localização física e máquina de estados
GET    /api/operador/inventario        # busca rápida por código físico, ESQ-XXXXX, ponto e estado
GET    /api/images/<id>                # requer login; redireciona para URL assinada ou retorna bytes
POST   /api/vision/analyze             # analisa foto (JPG/PNG/WebP) via Gemini Vision e sugere campos
```

*(Também existe a camada de compatibilidade `/api/itens` em `application/api/mvp.py`.)*

## Posse e Correspondências (`/api`)

```text
GET   /api/items/<id>/challenge        # pergunta de segurança (sem expor detalhe confidencial)
POST  /api/items/<id>/claim            # valida resposta do reclamante (bloqueia após 3 erros)
GET   /api/matches
PATCH /api/matches/<id>                # confirmar ou descartar correspondência
```

## Entrega com Termo de Retirada (`/api/deliveries`)

```text
GET  /api/deliveries
POST /api/deliveries                   # multipart/form-data (CPF + documento JPG/PNG/WebP/PDF)
GET  /api/deliveries/<id>
POST /api/deliveries/<id>/confirm      # valida código de 6 dígitos enviado por e-mail
POST /api/deliveries/<id>/resend
POST /api/deliveries/<id>/cancel
GET  /api/deliveries/<id>/receipt      # retorna o termo de retirada em PDF
GET  /api/deliveries/<id>/document     # arquivo do documento do retirante (restrito)
PUT  /api/attendant/registration       # matrícula do atendente
```

## Pontos, Notificações e Administração (`/api`)

```text
GET   /api/points
POST  /api/points
PATCH /api/points/<id>
GET   /api/notifications
POST  /api/notifications/read-all
GET   /api/admin/overview
PATCH /api/admin/users/<id>
```

---
