# 📚 Gerenciamento do Acervo Pessoal (CRUD de Livros)

## Descrição funcional

- **Como** um usuário autenticado
- **Quero** poder adicionar, listar, editar e remover livros
- **Para que** eu possa ter controle total sobre meu acervo literário e acompanhar o status das minhas leituras

---

## Critérios de Aceitação

- A tela inicial (Dashboard) deve exibir todos os livros cadastrados pelo usuário com suas principais informações
- O usuário deve conseguir abrir um formulário para criar um novo livro informando **Título, Autor, Gênero** e **Status de Leitura** (`Lendo`, `Lido`, `Quero Ler`)
- O usuário deve poder clicar em um livro para **editar** suas informações ou alterar seu status
- O usuário deve poder **deletar** um livro, passando por um **modal de confirmação** antes da exclusão definitiva

---

## 🧪 Cenários de Teste (Gherkin)

```gherkin
Funcionalidade: Gerenciar livros do acervo

  Cenário: Adicionar um livro com dados válidos
    Dado que o usuário está autenticado e no Dashboard
    Quando preenche Título e Autor e seleciona o Status "Lendo"
    E clica em "Salvar"
    Então o livro aparece no topo da listagem do Dashboard

  Cenário: Tentar adicionar um livro sem título
    Dado que o usuário está no formulário de novo livro
    Quando deixa o campo "Título" vazio e clica em "Salvar"
    Então o sistema exibe mensagem "Título é obrigatório"
    E não cria o registro

  Cenário: Editar o status de um livro
    Dado que o usuário possui um livro com status "Quero Ler"
    Quando clica no livro e altera o status para "Lido"
    E salva as alterações
    Então o livro é atualizado na listagem com o novo status

  Cenário: Deletar um livro com confirmação
    Dado que o usuário possui livros no Dashboard
    Quando clica em "Excluir" em um livro
    Então um modal de confirmação é exibido
    Quando confirma a exclusão
    Então o livro é removido da listagem permanentemente

  Cenário: Usuário não vê livros de outro usuário
    Dado que dois usuários diferentes possuem livros cadastrados
    Quando o Usuário A acessa o Dashboard
    Então ele vê apenas os seus próprios livros
```

---

## Regras de Negócio

- 🔗 Cada livro deve estar obrigatoriamente vinculado ao `userId` de quem o criou
- 🔒 As consultas retornam **estritamente** os livros do usuário autenticado
- 🗓️ A listagem é ordenada dos **mais recentemente adicionados** para os mais antigos

---

## Regras de Validação

| Campo | Regra |
|---|---|
| Título | Obrigatório |
| Autor | Obrigatório |
| Status | Deve ser um dos valores: `Lendo`, `Lido`, `Quero Ler` |
| Páginas | Se informado, deve ser numérico e maior que zero |

---

## ✅ Definition of Done

- [x] Controllers, Models e Rotas de CRUD implementadas na API e protegidas pelo middleware JWT
- [x] Telas do Frontend (Dashboard e formulários) construídas com estado global/local e chamadas de API
- [x] Tratamentos de `Loading`, sucesso e erro (`Toast/Snackbar`) implementados
- [x] Design fiel ao planejado (Dark mode) e código revisado
