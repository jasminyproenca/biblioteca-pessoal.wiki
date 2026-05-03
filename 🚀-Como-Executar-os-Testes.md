# 🚀 Como Executar os Testes

Este guia explica como configurar o ambiente e executar todos os tipos de teste do projeto **Gestão de Biblioteca Pessoal** localmente.

---

## ✅ Pré-requisitos

Antes de executar qualquer teste, certifique-se de ter instalado:

| Ferramenta | Versão mínima | Verificar |
|---|---|---|
| Node.js | 18+ | `node --version` |
| npm | 9+ | `npm --version` |
| K6 | Última estável | `k6 version` |
| Git | Qualquer | `git --version` |

> 💡 **Instalar o K6:** Acesse [k6.io/docs/get-started/installation](https://k6.io/docs/get-started/installation/) e siga as instruções para Windows/Mac/Linux.

---

## 📁 Estrutura do Monorepo

```
biblioteca-pessoal/
├── gestao-biblioteca-api/          ← Backend (Node.js + Express)
├── gestao-biblioteca-web/          ← Frontend (React + Vite)
├── gestao-biblioteca-testes-web/   ← Testes E2E (Cypress)
├── gestao-biblioteca-api-performance/ ← Testes de Performance (K6)
└── package.json                    ← Scripts do monorepo
```

---

## 🔧 1. Preparação do Ambiente

### Passo 1 — Clone o repositório e instale as dependências

```bash
git clone https://github.com/jasminyproenca/biblioteca-pessoal.git
cd biblioteca-pessoal
npm install
```

### Passo 2 — Inicie a API (necessário para todos os testes)

```bash
cd gestao-biblioteca-api
npm install
npm run dev
```

> ✅ A API deve estar rodando em `http://localhost:3000` antes de executar qualquer teste.

### Passo 3 — Inicie o Frontend (necessário apenas para testes E2E)

```bash
cd gestao-biblioteca-web
npm install
npm run dev
```

> ✅ O Frontend deve estar rodando em `http://localhost:5173` para os testes Cypress.

---

## 🌐 2. Testes E2E com Cypress

Os testes E2E validam os **fluxos completos do usuário** na interface web.

### Modo Interativo (com interface visual)

```bash
cd gestao-biblioteca-testes-web
npm install
npx cypress open
```

> Na interface do Cypress, selecione **E2E Testing** e escolha o navegador de sua preferência.

### Modo Headless (linha de comando / CI)

```bash
cd gestao-biblioteca-testes-web
npx cypress run
```

### Executar uma spec específica

```bash
npx cypress run --spec "cypress/e2e/login.cy.js"
```

### Cenários cobertos pelos testes E2E

| Arquivo | Cenários |
|---|---|
| `login.cy.js` | Cadastro, login válido, login inválido |
| `books.cy.js` | Adicionar, editar, deletar livros |
| `wishlist.cy.js` | Adicionar, remover e mover para biblioteca |

---

## 🔌 3. Testes de Integração da API com Mocha + Supertest

Os testes de integração validam os **endpoints da API** diretamente, sem passar pelo Frontend.

```bash
cd gestao-biblioteca-api
npm run test
```

### Ver relatório HTML (Mochawesome)

```bash
npm run test:report
```

> O relatório será gerado em `mochawesome-report/mochawesome.html`. Abra no navegador para visualizar.

### Endpoints cobertos pelos testes de integração

| Endpoint | Método | Cenário |
|---|---|---|
| `/api/auth/register` | POST | Cadastro com dados válidos e inválidos |
| `/api/auth/login` | POST | Login com credenciais corretas e incorretas |
| `/api/books` | GET/POST | Listar e criar livros (autenticado) |
| `/api/books/:id` | PUT/DELETE | Editar e remover livros (autenticado) |
| `/api/wishlist` | GET/POST | Listar e adicionar à wishlist |
| `/api/wishlist/:id/move` | POST | Mover item da wishlist para a biblioteca |

---

## ⚡ 4. Testes de Performance com K6

Os testes de performance validam o **comportamento da API sob carga**.

### Pré-requisito: API deve estar rodando

```bash
# Em um terminal separado, inicie a API:
cd gestao-biblioteca-api
npm run dev
```

### Executar teste de carga (Load Test)

```bash
cd gestao-biblioteca-api-performance
k6 run scripts/load-test.js
```

### Executar teste de stress

```bash
k6 run scripts/stress-test.js
```

### Gerar relatório em JSON (para análise posterior)

```bash
k6 run --out json=results/resultado.json scripts/load-test.js
```

### Métricas monitoradas pelo K6

| Métrica | Meta |
|---|---|
| `http_req_duration` (p95) | < 500ms |
| `http_req_failed` | < 1% |
| `vus` (usuários virtuais simultâneos) | Configurável por script |

---

## 🛠️ Troubleshooting

### ❌ Cypress não encontra o Frontend
> Verifique se o Frontend está rodando em `http://localhost:5173`.
> Confirme a `baseUrl` no arquivo `cypress.config.js`.

### ❌ Testes de integração falham com "Connection refused"
> A API precisa estar rodando antes de executar `npm run test`.
> Execute `npm run dev` na pasta `gestao-biblioteca-api` primeiro.

### ❌ K6 não reconhecido como comando
> Instale o K6 seguindo o [guia oficial](https://k6.io/docs/get-started/installation/).
> No Windows, pode ser necessário adicionar ao PATH após a instalação.

---

## 🔗 Links Rápidos

- [[Home]] — Visão geral do projeto
- [[Testes e Qualidade de Software]] — Política, Estratégia, Plano e Relatório
- [[User Story 1 — Cadastro e Login]]
- [[User Story 2 — Gerenciar Livros]]
- [[User Story 3 — Gerenciar Wishlist]]
