# Entrega com Respaldo Legal

> **US05** — Como atendente do posto de coleta, quero registrar a entrega do objeto com o CPF e documento com foto
> do retirante para ter respaldo legal caso o item seja contestado posteriormente.

O checkout de entrega registra a retirada de um item encontrado em um ponto de coleta e emite um **termo digital
em PDF** com data e hora, identificação do item, CPF mascarado do retirante e matrícula do atendente responsável.

## Fluxo

```text
Atendente abre Entregas → Nova entrega
        ↓
Item + nome + CPF + e-mail do retirante + foto do documento
        ↓
Entrega PENDENTE + código de 6 dígitos enviado por e-mail
        ↓
Retirante informa o código ao atendente
        ↓
Termo em PDF emitido + item marcado como DEVOLVIDO
```

A devolução reaproveita o fluxo existente de itens: pontuação do achador, notificações e liberação do item
correspondente continuam iguais.

## Telas

| Tela | Caminho | Perfil |
| --- | --- | --- |
| Lista de entregas | `/painel/entregas` | Operador e administrador (auditoria) |
| Nova entrega | `/painel/entregas/nova` | Operador de ponto |
| Confirmação por código | `/painel/entregas/{id}/confirmar` | Operador de ponto |
| Detalhe, termo e contestação | `/painel/entregas/{id}` | Operador responsável e administrador |

O operador cadastra a matrícula uma única vez; ela é impressa no termo de entrega e não pode ser repetida por
outro atendente. A captura do documento pode ser feita pela câmera do dispositivo ou pelo envio de um arquivo
JPG, PNG, WebP **ou PDF** de até 5 MB.

## Segurança e LGPD

- **O CPF completo não é armazenado.** O sistema guarda apenas a máscara (`***.982.247-**`) e um HMAC do CPF,
  usado para conferir uma contestação sem expor o dado.
- **Código de confirmação** aleatório, com validade de 15 minutos, no máximo 5 tentativas (depois a entrega é
  cancelada) e até 3 reenvios com intervalo de 60 segundos. Apenas o HMAC do código é persistido.
- **Documento com foto** validado pela assinatura real do arquivo e servido somente a quem tem acesso à entrega,
  com SHA-256 registrado no termo.
- **Termo imutável**: o PDF é gravado uma única vez e recebe um código de verificação (HMAC) que detecta
  adulteração. Os dados de item, ponto e atendente são copiados para a entrega, então o termo sobrevive à
  exclusão do item.
- **Histórico público do item** cita apenas o número do termo, sem nome nem CPF.
- **Perfis**: apenas o operador do posto registra, confirma e cancela; o administrador consulta e audita; a
  comunidade não tem acesso.

## Contestação

Na tela de detalhe, a equipe informa o CPF apresentado. O sistema confere o CPF com o HMAC registrado e verifica
a integridade do termo e da imagem do documento, sem revelar o CPF completo. O mesmo resultado está disponível
na API (`POST /api/deliveries/{id}/verify`).

## Configuração

| Variável | Uso |
| --- | --- |
| `SECRET_KEY` / `DELIVERY_HMAC_KEY` | assinatura dos códigos e do termo (use chave forte e estável) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | envio real do código por e-mail |
| `SMTP_STARTTLS`, `SMTP_SSL` | transporte seguro do SMTP |
| `DELIVERY_REQUIRE_CHECKOUT` | `true` exige o termo para devolver itens em ponto de coleta |

Sem `SMTP_HOST`, o e-mail é impresso no console do servidor (modo desenvolvimento); o código nunca aparece na
tela. Em produção, defina as variáveis de e-mail e a chave de assinatura.

## API

| Método | Endpoint |
| --- | --- |
| GET / PUT | `/api/attendant/registration` |
| GET / POST | `/api/deliveries` |
| GET | `/api/deliveries/{id}` |
| POST | `/api/deliveries/{id}/confirm` · `/resend` · `/cancel` · `/verify` |
| GET | `/api/deliveries/{id}/receipt` (PDF) · `/api/deliveries/{id}/document` (imagem) |

## Dados

| Tabela | Conteúdo |
| --- | --- |
| `attendant_profiles` | matrícula do atendente (`registration_number`, única) |
| `deliveries` | dados copiados do item/atendente, retirante (CPF mascarado + HMAC) e estado do código |
| `delivery_documents` | imagem/PDF do documento com foto (com `sha256`) |
| `delivery_receipts` | termo em PDF gravado uma única vez (`verification_code` + `sha256`) |
| `delivery_events` | trilha de auditoria da entrega |

## Limitações

- O termo tem carimbo de tempo do servidor e código de verificação, mas não é assinatura digital ICP-Brasil.
- A política de retenção das imagens de documento deve ser definida com o jurídico.
- A captura pela câmera do navegador exige HTTPS (ou localhost).
