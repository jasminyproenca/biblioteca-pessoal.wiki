# 🔐 História: Cadastro e Autenticação de Usuário (Login)

## Descrição funcional

- **Como** um visitante
- **Quero** poder me cadastrar e realizar login no sistema
- **Para que** eu possa gerenciar minha biblioteca pessoal de forma segura e individual, acessando apenas os meus próprios dados

---

## Critérios de Aceitação

- A página de cadastro deve solicitar **Nome, E-mail e Senha**
- A página de login deve solicitar **E-mail e Senha**
- Após o cadastro realizado com sucesso, o sistema deve redirecionar o usuário para a **tela de login**
- Ao realizar o login com sucesso, o sistema deve gerar um **token JWT**, salvar a sessão e redirecionar para o **Dashboard principal**
- O sistema deve exibir **mensagens de erro amigáveis** para falhas de autenticação (ex: "E-mail ou senha inválidos")

---

## 🧪 Cenários de Teste (Gherkin)

```gherkin
Funcionalidade: Cadastro de usuário

  Cenário: Cadastro com dados válidos
    Dado que o visitante acessa a página de cadastro
    Quando preenche Nome, E-mail válido e Senha com mínimo de 6 caracteres
    E clica em "Cadastrar"
    Então o sistema cria a conta com a senha hasheada
    E redireciona para a página de login

  Cenário: Cadastro com e-mail já existente
    Dado que o e-mail já está cadastrado na base
    Quando o visitante tenta se cadastrar com o mesmo e-mail
    Então o sistema exibe a mensagem "E-mail já está em uso"
    E não cria um novo usuário

  Cenário: Login com credenciais válidas
    Dado que o usuário possui uma conta ativa
    Quando informa e-mail e senha corretos na tela de login
    Então o sistema gera um token JWT
    E redireciona para o Dashboard principal
    E salva o token no localStorage

  Cenário: Login com senha incorreta
    Dado que o usuário possui uma conta ativa
    Quando informa e-mail correto mas senha errada
    Então o sistema exibe "E-mail ou senha inválidos"
    E não redireciona para o Dashboard
```

---

## Regras de Negócio

- ❌ Não é permitido que dois usuários compartilhem o mesmo e-mail
- 🔒 A senha **nunca** é salva em texto plano — deve ser processada por hash **bcrypt**
- ⏱️ O sistema utiliza **JWT** para manter a sessão com expiração de **24 horas**

---

## Regras de Validação

| Campo | Regra |
|---|---|
| Nome | Obrigatório |
| E-mail | Obrigatório · Formato válido (com `@` e domínio) |
| Senha | Obrigatória · Mínimo de 6 caracteres |

---

## ✅ Definition of Done

- [x] Rotas `/register` e `/login` desenvolvidas e testadas na API
- [x] Telas de cadastro e login implementadas em React e integradas via Axios
- [x] Token JWT salvo no `localStorage` e enviado no header `Authorization` nas requisições subsequentes
- [x] Sem erros no console e código versionado no repositório
