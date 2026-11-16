# 4. Definição Tecnológica

## 4.1 Frontend — HTML, CSS e JavaScript

O frontend será desenvolvido com **HTML, CSS e JavaScript**.

### Justificativa

A escolha é adequada ao formato de aplicação web e apresenta baixa complexidade inicial. Permite criar formulários, filtros, consultas, upload de imagens e integração com a API REST diretamente pelo navegador.

## 4.2 Backend — Python + Flask

O backend será desenvolvido em **Python utilizando Flask**.

### Justificativa

A escolha considera o escopo do projeto e o conhecimento técnico disponível na equipe.

O Flask oferece:

- simplicidade de desenvolvimento;
- baixa complexidade inicial;
- facilidade para criação de APIs REST;
- integração com PostgreSQL;
- amplo ecossistema de bibliotecas;
- facilidade para testes;
- facilidade para implementar os padrões de projeto utilizados;
- possibilidade de organizar o código em Controllers, Services e Repositories.

Java com Spring Boot seria uma alternativa tecnicamente robusta, mas adicionaria complexidade caso a equipe não possua domínio da tecnologia. Para a escala esperada do projeto acadêmico, o desempenho do Flask é considerado suficiente.

## 4.3 Banco de Dados — PostgreSQL

O **PostgreSQL** será utilizado como banco relacional.

### Justificativa

- modelagem relacional robusta;
- integridade referencial;
- suporte a transações;
- propriedades ACID;
- consultas estruturadas;
- integração com Python;
- adequado aos relacionamentos entre usuários, itens, matches, postos e recompensas.

## 4.4 Armazenamento de imagens — Supabase Storage

O **Supabase Storage** será utilizado para armazenar fotografias dos itens no
MVP, pois a equipe definiu que não serão utilizados serviços pagos.

O Supabase Storage fornece buckets para arquivos enviados pelos usuários. As
imagens não serão armazenadas
diretamente como arquivos binários no PostgreSQL. O banco mantém os dados
estruturados e o caminho do objeto no bucket, como
`items/{item_id}/{uuid}.jpg`.

O backend Flask utilizará a Supabase service role key para enviar as imagens.
Essa chave ficará somente no backend, nunca no navegador. A aplicação deve
validar tamanho e tipo MIME antes do upload e não deve tornar o bucket inteiro
público. Para exibir uma imagem, o backend fornece uma URL assinada temporária
ou utiliza o fallback em banco de dados (`DATABASE`) quando as credenciais do
Storage não estão definidas.

## 4.5 E-mail SMTP (Brevo) e Análise Visual (Gemini Vision API)

- **E-mail transacional (Brevo via SMTP porta `2525`):** usado para enviar códigos de confirmação de retirada (US05) e avisos automáticos de correspondência (US09), contornando o bloqueio de portas SMTP padrão no plano gratuito do Render.
- **Gemini Vision API:** usada opcionalmente via HTTPS (`vision_service.py`) para extrair categoria, cor, marca, resumo e tags visuais das fotos enviadas no cadastro (US12).

---
