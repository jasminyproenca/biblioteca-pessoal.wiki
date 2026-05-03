## Descrição:
Sistema de Gestão de Biblioteca Pessoal com autenticação e controle de livros
Como usuário da aplicação, quero criar uma conta e gerenciar minha biblioteca pessoal, para organizar meus livros, acompanhar o status das leituras, manter uma lista de desejos e registrar minhas avaliações e resenhas.


## Objetivo do épico:
Entregar uma API REST que permita autenticação de usuários e gerenciamento básico de biblioteca pessoal com persistência em memória, documentação Swagger e testes automatizados.


## Escopo incluído no épico:
* Cadastro de usuário
* Login com JWT
* Consulta do usuário autenticado
* Cadastro de livros
* Listagem de livros do usuário
* Atualização de livro
* Remoção de livro
* Gestão de wishlist
* Swagger
* Testes automatizados


## Critérios de aceite do épico:
* A API deve permitir autenticação com JWT.
* O usuário autenticado deve conseguir gerenciar apenas os próprios livros e itens da wishlist.
* A documentação Swagger deve estar disponível por endpoint.
* Os testes automatizados principais devem estar implementados.


