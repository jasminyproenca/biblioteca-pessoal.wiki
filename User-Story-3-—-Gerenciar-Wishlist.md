## História: Gerenciamento da Lista de Desejos (Wishlist)

## Descrição funcional: 
* Como um usuário autenticado
* Quero poder gerenciar uma lista separada contendo livros que desejo adquirir
* Para que eu mantenha um registro de minhas futuras compras sem misturá-las com o meu acervo atual

## Critérios de Aceitação:

* A wishlist deve ser acessada através de um menu ou aba específica, separada da listagem principal de livros.
* O usuário deve conseguir adicionar itens informando apenas dados básicos como Título e Autor.
* O usuário deve poder remover com facilidade um livro da sua lista de desejos.
* O usuário deve ter uma ação direta ("Comprado" ou "Mover para Biblioteca") que tire o item da wishlist e o insira na listagem oficial de livros. 

## Regras de Negócio:

* Assim como os livros, os itens de wishlist pertencem unicamente a um userId.
* A operação de "migração" (Mover para biblioteca) deve consistir em duas ações no banco: criar o registro na tabela de livros e excluir o registro da tabela de wishlist (garantindo que se uma falhar, a outra reverta).


## Regras de validação:
* O campo "Título" é de preenchimento obrigatório.
* O sistema deve impedir a inclusão de um livro duplicado (mesmo título e mesmo autor) na wishlist de um mesmo usuário, retornando um aviso de que o livro já está na lista.


## Definition of Done:
* Toda a camada de backend (rotas, controller, service) desenvolvida para a Wishlist.
* O endpoint customizado que move o livro da Wishlist para os Livros foi criado e testado.
* A Interface de usuário para a wishlist está pronta e integrada com a API.
* A ação de mover para a biblioteca principal funciona sem a necessidade de recarregar a página (o frontend atualiza o estado local após o sucesso da API).


