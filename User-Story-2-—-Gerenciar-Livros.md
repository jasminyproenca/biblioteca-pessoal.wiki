# História: Gerenciamento do Acervo Pessoal (CRUD de Livros) 

## Descrição funcional: 
* Como um usuário autenticado
* Quero poder adicionar, listar, editar e remover livros
* Para que eu possa ter controle total sobre meu acervo literário e acompanhar o status das minhas leituras.

## Critérios de Aceitação:

* A tela inicial (Dashboard) deve exibir todos os livros que o usuário já cadastrou, com suas principais informações.
* O usuário deve conseguir abrir um formulário para criar um novo livro informando Título, Autor, Gênero e Status de Leitura (Lendo, Lido, Quero Ler).
* O usuário deve poder clicar em um livro existente para editar suas informações ou alterar seu status.
* O usuário deve poder deletar um livro do sistema, devendo passar por um modal de confirmação antes da exclusão definitiva.

## Regras de Negócio:

* Cada registro de livro deve estar obrigatoriamente atrelado ao userId de quem o criou.
* As consultas de listagem devem retornar estritamente os livros atrelados ao usuário que está fazendo a requisição.
* A listagem de livros deve, por padrão, ordenar os livros dos mais recentemente adicionados para os mais antigos. 

## Regras de validação:

* Os campos "Título" e "Autor" são absolutamente obrigatórios para a criação e edição de um livro.
* O campo "Status" deve aceitar apenas os valores pré-definidos definidos na aplicação.
* Se implementado campo de "Páginas", este valor deve ser numérico e maior que zero. 

## Definition of Done:

* Controllers, Models e Rotas de CRUD de livros implementadas na API e protegidas pelo middleware de autenticação JWT.
* Telas do Frontend (Dashboard e formulários de livro) construídas, utilizando estado global/local e chamadas de API completas.
* Tratamentos de carregamento (Loading) e sucesso/erro (Toast/Snackbar) implementados no fluxo do usuário.
* Código revisado, testado manualmente (ou via testes automatizados) e com o design fiel ao planejado (Dark mode, etc).
