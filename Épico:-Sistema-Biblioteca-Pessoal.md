# 📦 [EPIC] Sistema Biblioteca Pessoal

## Descrição

Desenvolvimento de uma aplicação web Fullstack para gerenciamento de biblioteca pessoal, com autenticação segura via JWT, operações CRUD de livros, gestão de wishlist e documentação de API via Swagger.

Este épico concentra todas as funcionalidades que compõem o sistema, desde o cadastro do usuário até o controle completo do acervo literário pessoal.

---

## 🎯 Objetivos de Negócio

- Permitir que cada usuário gerencie seu próprio acervo de livros de forma privada e segura
- Oferecer uma experiência fluida para controle de leituras e lista de desejos
- Servir como projeto de portfólio demonstrando competências em desenvolvimento Fullstack e qualidade de software

---

## 🛠️ Stack Tecnológico

| Camada | Tecnologia |
|---|---|
| **Backend** | Node.js, Express, JWT, bcrypt |
| **Frontend** | React, Vite, Zustand, Axios |
| **Banco de Dados** | Em memória |
| **Documentação da API** | Swagger |
| **Testes E2E** | Cypress |
| **Testes de API** | Mocha, Supertest, Mochawesome |
| **Testes de Performance** | K6 |

---

## 📋 Escopo do Épico

| Funcionalidade | Descrição |
|---|---|
| 🔐 Autenticação | Cadastro e login de usuário com JWT e bcrypt |
| 📚 Gerenciar Livros | CRUD completo com status de leitura e isolamento por usuário |
| ❤️ Gerenciar Wishlist | Lista de desejos com migração atômica para a biblioteca |
| 📄 Documentação Swagger | Documentação interativa de todos os endpoints da API |
| 🧪 Testes Automatizados | Cobertura E2E (Cypress), integração (Supertest) e performance (K6) |

---

## ✅ Critérios de Aceitação do Épico

- [ ] Usuários conseguem se cadastrar e fazer login com segurança (senha hasheada com bcrypt, sessão via JWT)
- [ ] Cada usuário acessa e gerencia **exclusivamente** os seus próprios dados (livros e wishlist)
- [ ] CRUD de livros e wishlist funcionando de ponta a ponta (API + Interface)
- [ ] Swagger disponível e documentando todos os endpoints
- [ ] Suíte de testes automatizados implementada e executável localmente

---

## 📖 User Stories do Épico

| ID | Título | Status |
|---|---|---|
| [[User Story 1 — Cadastro e Login]] | Cadastro e autenticação de usuário | ✅ Implementado |
| [[User Story 2 — Gerenciar Livros]] | CRUD completo do acervo pessoal | ✅ Implementado |
| [[User Story 3 — Gerenciar Wishlist]] | Lista de desejos com migração para biblioteca | ✅ Implementado |

---

## 🧪 Qualidade e Testes

Toda a estratégia de testes deste épico está documentada de acordo com o padrão **ISO/IEC 29119-3**.

- 📄 [[Testes e Qualidade de Software]] — Política, Estratégia Organizacional, Plano e Relatório de Sessão
- 🚀 [[Como Executar os Testes]] — Guia prático para rodar Cypress, Supertest e K6 localmente

---

## 🔗 Links Rápidos

- [[Home]] — Voltar para a visão geral do projeto
