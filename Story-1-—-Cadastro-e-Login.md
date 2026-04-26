# História:

Cadastro e login de usuário para acesso à biblioteca pessoal
Como usuário
Quero criar uma conta e fazer login
Para acessar minha biblioteca pessoal com segurança e gerenciar meus livros.


# Descrição funcional:
A API deve permitir o cadastro de um novo usuário com nome, username, e-mail e senha. Após o cadastro, o usuário deve conseguir fazer login com e-mail e senha e receber um token JWT para acessar rotas protegidas.

## Critérios de Aceitação:
* Cadastro: O sistema deve permitir a criação de uma conta solicitando Nome, E-mail e Senha.
* Validação de E-mail: O sistema não deve permitir o cadastro de um e-mail que já existe no banco de dados, exibindo uma mensagem de erro apropriada.
* Segurança: A senha do usuário deve ser salva de forma criptografada no banco de dados.
* Login: O sistema deve permitir o acesso apenas com credenciais válidas (E-mail e Senha).
* Feedback de Erro: Se a senha ou e-mail estiverem incorretos, o sistema deve exibir uma mensagem informando falha na autenticação (sem especificar qual dos dois está errado, por segurança).
* Sessão: Após o login bem-sucedido, o sistema deve gerar um token (JWT) para manter a sessão ativa e redirecionar o usuário para a página inicial do sistema.

## Regras de Negócio:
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


