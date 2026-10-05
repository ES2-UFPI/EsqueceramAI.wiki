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

## 4.4 Firebase Storage

O **Firebase Storage** será utilizado para armazenar fotografias dos itens.

As imagens não serão armazenadas diretamente como arquivos binários no PostgreSQL. O banco mantém os dados estruturados e a referência necessária para a imagem.

## 4.5 Firebase Cloud Messaging

O **Firebase Cloud Messaging (FCM)** será utilizado para notificações.

O backend poderá acionar o FCM quando houver um evento relevante, como a identificação de um possível match.

---
