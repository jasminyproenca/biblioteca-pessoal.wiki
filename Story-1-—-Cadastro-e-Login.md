# História:

Cadastro e login de usuário para acesso à biblioteca pessoal
Como usuário
Quero criar uma conta e fazer login
Para acessar minha biblioteca pessoal com segurança e gerenciar meus livros.


# Descrição funcional:
A API deve permitir o cadastro de um novo usuário com nome, username, e-mail e senha. Após o cadastro, o usuário deve conseguir fazer login com e-mail e senha e receber um token JWT para acessar rotas protegidas.

# 

## Critérios de aceite:
* Deve existir endpoint para cadastro de usuário.
* Deve existir endpoint para login.
* O e-mail deve ser único.
* O username deve ser único.
* A senha não pode ser retornada na resposta.
* O login deve retornar token JWT em caso de sucesso.
* Rotas protegidas devem exigir Bearer Token válido.
* Deve existir rota para obter os dados do usuário autenticado.


## Regras de validação:
* name obrigatório
* username obrigatório e único
* email obrigatório, válido e único
* password obrigatória com regra mínima definida pela API


## Definition of Done:
* Endpoints implementados
* Validações implementadas
* Testes passando
* Swagger documentado
* README atualizado.


