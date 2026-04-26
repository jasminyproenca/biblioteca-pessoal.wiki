## História: Cadastro e Autenticação de Usuário (Login)

## Descrição funcional: 
* Como um visitante
* Quero poder me cadastrar e realizar login no sistema 
* Para que eu possa gerenciar minha biblioteca pessoal de forma segura e individual, acessando apenas os meus próprios dados.


## Critérios de Aceitação:

* A página de cadastro deve solicitar Nome, E-mail e Senha.
* A página de login deve solicitar E-mail e Senha.
* Após o cadastro realizado com sucesso, o sistema deve redirecionar o usuário para a tela de login.
* Ao realizar o login com sucesso, o sistema deve gerar um token de acesso, salvar a sessão e redirecionar o usuário para o Dashboard principal.
* O sistema deve exibir mensagens de erro amigáveis para falhas de autenticação (ex: "E-mail ou senha inválidos") ou erros de cadastro.


## Regras de Negócio:
* Não é permitido que dois usuários compartilhem o mesmo endereço de e-mail na base de dados.
* A senha do usuário não pode ser salva em texto plano, deve ser processada por uma função de hash (ex: bcrypt) antes de ser persistida no banco de dados.
* O sistema utilizará a arquitetura JWT (JSON Web Tokens) para manter a sessão do usuário autêntica, com um tempo de expiração definido (ex: 24 horas). 


## Regras de validação:
* O campo e-mail deve ter um formato válido (conter "@" e domínio).
* A senha deve possuir um tamanho mínimo de 6 caracteres.
* Todos os campos (nome, e-mail e senha no cadastro; e-mail e senha no login) são de preenchimento obrigatório.


## Definition of Done:
* Rotas de API de /register e /login desenvolvidas e testadas.
* Telas de cadastro e login implementadas em React e integradas com a API via Axios.
* O Token JWT está sendo salvo no Frontend (ex: localStorage) e as requisições subsequentes do Axios estão interceptando e enviando esse token no Header de Autorização.
* Nenhum erro no console e código versionado no repositório.

