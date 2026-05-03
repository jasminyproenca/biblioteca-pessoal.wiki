# ❤️ Gerenciamento da Lista de Desejos (Wishlist)

## Descrição funcional

- **Como** um usuário autenticado
- **Quero** poder gerenciar uma lista separada com livros que desejo adquirir
- **Para que** eu mantenha um registro das minhas futuras compras sem misturá-las com o meu acervo atual

---

## Critérios de Aceitação

- A Wishlist deve ser acessada por um **menu ou aba específica**, separada da listagem principal de livros
- O usuário deve conseguir adicionar itens informando apenas **Título e Autor**
- O usuário deve poder **remover** um item da lista de desejos com facilidade
- O usuário deve ter a ação **"Mover para Biblioteca"** que retira o item da Wishlist e o insere na listagem de livros

---

## 🧪 Cenários de Teste (Gherkin)

```gherkin
Funcionalidade: Gerenciar a Wishlist

  Cenário: Adicionar um livro à Wishlist
    Dado que o usuário está na página da Wishlist
    Quando informa o Título e clica em "Adicionar"
    Então o livro aparece na lista de desejos

  Cenário: Tentar adicionar livro duplicado na Wishlist
    Dado que o usuário já tem "Dom Casmurro" de "Machado de Assis" na Wishlist
    Quando tenta adicionar o mesmo livro novamente
    Então o sistema exibe "Este livro já está na sua lista de desejos"
    E não cria um registro duplicado

  Cenário: Remover um livro da Wishlist
    Dado que o usuário tem livros na Wishlist
    Quando clica em "Remover" em um item
    Então o livro é excluído da lista de desejos

  Cenário: Mover um livro da Wishlist para a Biblioteca
    Dado que o usuário tem um livro na Wishlist
    Quando clica em "Mover para Biblioteca"
    Então o sistema cria o livro no acervo principal
    E remove o item da Wishlist
    E a interface atualiza sem recarregar a página

  Cenário: Wishlist é privada por usuário
    Dado que dois usuários diferentes possuem itens na Wishlist
    Quando o Usuário B acessa a Wishlist
    Então ele vê apenas os seus próprios itens de desejo
```

---

## Regras de Negócio

- 🔗 Os itens da Wishlist pertencem **unicamente** ao `userId` do usuário autenticado
- ⚛️ A operação **"Mover para Biblioteca"** é **atômica**: cria o livro no acervo **e** exclui da Wishlist — se uma falhar, a outra reverte (rollback)

---

## Regras de Validação

| Campo | Regra |
|---|---|
| Título | Obrigatório |
| Livro duplicado | Mesmo título + mesmo autor → bloqueado com mensagem de aviso |

---

## ✅ Definition of Done

- [x] Toda a camada backend (rotas, controller, service) da Wishlist implementada
- [x] Endpoint customizado de "Mover para Biblioteca" criado e testado
- [x] Interface da Wishlist pronta e integrada com a API
- [x] A ação de mover para a biblioteca atualiza o estado local sem recarregar a página
