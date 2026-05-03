# 📚 Bem-vindo à Wiki do projeto Gestão de Biblioteca Pessoal

Esta Wiki centraliza toda a documentação, planejamento ágil e especificações técnicas do projeto.
Ela foi construída para demonstrar não apenas o código, mas o **processo completo de engenharia de software** por trás dele.

---

## 🎯 Sobre o Projeto

O **Gestão de Biblioteca Pessoal** é uma aplicação web Fullstack desenvolvida para gerenciar acervos literários de forma privada e segura.

**O usuário pode:**
- 📖 Catalogar livros com título, autor, gênero e status de leitura
- 🔄 Acompanhar o progresso: `Lendo`, `Lido`, `Quero Ler`
- ❤️ Gerenciar uma **Wishlist** de livros que deseja adquirir
- 🔐 Ter seus dados totalmente isolados via autenticação JWT

> Este projeto foi construído como parte do meu portfólio, com forte foco em **boas práticas de engenharia de software**, **arquitetura limpa** e **qualidade de software** (testes E2E, integração e performance).

<img width="276" height="340" alt="Imagem-sistema-Login" src="https://github.com/user-attachments/assets/800fbae0-0e3d-4a3b-93b7-dcadbe9351ef" />


---

## 🛠️ Stack Tecnológico

| Camada | Tecnologia |
|---|---|
| **Backend** | Node.js, Express, JWT |
| **Frontend** | React, Vite, Zustand, Axios |
| **Banco de Dados** | Em Memória |
| **Testes E2E** | Cypress |
| **Testes de API** | Mocha, Supertest, Mochawesome |
| **Performance** | K6 |
| **Documentação API** | Swagger |

---

## 📊 Status do Projeto

| Item | Descrição | Status |
|---|---|---|
| 🔐 Autenticação (JWT) | Cadastro, login e proteção de rotas | ✅ Implementado |
| 📚 CRUD de Livros | Adicionar, listar, editar e remover livros | ✅ Implementado |
| ❤️ Gestão de Wishlist | Lista de desejos com migração para biblioteca | ✅ Implementado |
| 📄 Documentação Swagger | Documentação de todos os endpoints | ✅ Implementado |
| 🧪 Testes E2E (Cypress) | Fluxos principais do Frontend | ✅ Implementado |
| ⚡ Testes de Performance (K6) | Carga e stress na API | ✅ Implementado |

---

## 🗂️ Índice da Documentação

### 📌 Visão Geral
- [Sistema Biblioteca Pessoal](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/%5BEPIC%5D-Sistema-Biblioteca-Pessoal) — Épico principal: escopo, objetivos e critérios de aceite

### 📖 Histórias de Usuário (User Stories)
- [User Story 1: Cadastro e Login](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/%5BUser-Story-1%5D-Cadastro-e-Login) — Autenticação e sessão do usuário
- [User Story 2: Gerenciar Livros](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/%5BUser-Story-2%5D-Gerenciar-Livros) — CRUD completo do acervo
- [User Story 3: Gerenciar Wishlist](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/%5BUser-Story-3%5D-Gerenciar-Wishlist) — Lista de desejos com migração

### 🧪 Qualidade de Software
- [Testes e Qualidade de Software](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/Testes-e-Qualidade-de-Software) — Política, Estratégia, Plano e Relatório de Sessão
- [Análise de Riscos (PRISMA)](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/An%C3%A1lise-de-Riscos-(PRISMA)) — Matriz de risco e estratégia baseada em priorização
- [Como Executar os Testes](https://github.com/jasminyproenca/biblioteca-pessoal/wiki/Como-Executar-os-Testes) — Guia prático para rodar Cypress, Supertest e K6

---

## 👩‍💼 Nota para Recrutadores e Avaliadores

Esta Wiki demonstra minha capacidade de:

- ✅ **Levantar requisitos** e estruturá-los em Épicos e User Stories
- ✅ **Escrever critérios de aceitação** claros e testáveis
- ✅ **Definir regras de negócio** e validações de forma explícita
- ✅ **Aplicar Definition of Done** por funcionalidade
- ✅ **Documentar formalmente** seguindo padrões como ISO 29119
- ✅ **Priorizar testes com base em risco** usando a abordagem PRISMA
- ✅ **Planejar e executar testes** em múltiplos níveis (E2E, Integração, Performance)

> 💡 O código está disponível no repositório e todo o processo de desenvolvimento foi documentado aqui antes de qualquer linha ser escrita.
