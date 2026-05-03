# 🎯 Análise de Riscos — Abordagem PRISMA

A priorização dos testes neste projeto utiliza a abordagem **PRISMA** (*Product RISk MAnagement*), uma técnica de gestão de risco em produto de software que direciona o esforço de teste para as áreas que representam **maior risco ao negócio**.

> 💡 O princípio central do PRISMA é simples: **nem tudo precisa ser testado com a mesma profundidade**. Testar o que importa mais, com mais intensidade, é mais eficiente do que uma cobertura uniforme e superficial.

---

## 📐 O que é o PRISMA?

O PRISMA é um framework de análise de risco aplicado a testes de software. Ele combina dois fatores para calcular o nível de risco de cada funcionalidade:

| Fator | Descrição |
|---|---|
| **Impacto no Negócio** | Qual seria o prejuízo se essa funcionalidade falhasse em produção? |
| **Probabilidade de Falha** | Qual a chance dessa funcionalidade apresentar defeitos? |

A **nota de risco** é calculada multiplicando os dois fatores:

```
Nível de Risco = Impacto no Negócio × Probabilidade de Falha
```

---

## 📊 Escala de Avaliação

| Escala | Impacto no Negócio | Probabilidade de Falha |
|---|---|---|
| **1 — Baixo** | Funcionalidade secundária, pouco impacto ao usuário | Código estável, bem coberto ou simples |
| **2 — Médio** | Funcionalidade importante, mas com alternativa | Complexidade moderada ou histórico de bugs |
| **3 — Alto** | Funcionalidade crítica, impacto direto no usuário | Alta complexidade, muitas dependências ou novidade |

---

## 🗂️ Matriz de Risco PRISMA — Biblioteca Pessoal

| Funcionalidade / Módulo | Impacto no Negócio (1–3) | Probabilidade de Falha (1–3) | Nível de Risco | Quadrante PRISMA |
|:---|:---:|:---:|:---:|:---|
| **Autenticação (Login e JWT)** | 3 (Alto) | 2 (Médio) | **6 — ALTO** | 🔴 Prioridade Máxima |
| **Criação/Edição de Livros** | 3 (Alto) | 3 (Alto) | **9 — CRÍTICO** | 🔴 Prioridade Máxima |
| **Listagem e Busca de Livros** | 2 (Médio) | 2 (Médio) | **4 — MÉDIO** | 🟡 Prioridade Normal |
| **Lista de Desejos (Wishlist)** | 1 (Baixo) | 2 (Médio) | **2 — BAIXO** | 🟢 Baixa Prioridade |
| **Gestão do Perfil de Usuário** | 2 (Médio) | 1 (Baixo) | **2 — BAIXO** | 🟢 Baixa Prioridade |
| **Performance sob Carga (K6)** | 3 (Alto) | 2 (Médio) | **6 — ALTO** | 🔴 Prioridade Máxima |

---

## 🎯 Estratégia de Esforço Baseada no Risco

### 🔴 Crítico / Alto — Nota 6 a 9 → 70% do esforço de testes

Funcionalidades: **Criação/Edição de Livros**, **Autenticação**, **Performance**

- Testes de API exaustivos cobrindo todos os cenários de validação (campos obrigatórios, tipos inválidos, limites)
- Testes E2E (Cypress) simulando todos os cenários de erro do usuário
- Testes de regressão automáticos a cada nova entrega
- Scripts K6 configurados com thresholds rígidos de performance

### 🟡 Médio — Nota 3 a 4 → 20% do esforço de testes

Funcionalidades: **Listagem e Busca de Livros**

- Testes focados no **Happy Path** (caminho feliz)
- Testes de integração dos endpoints principais
- Validação de ordenação e retorno correto dos dados

### 🟢 Baixo — Nota 1 a 2 → 10% do esforço de testes

Funcionalidades: **Wishlist**, **Perfil de Usuário**

- Testes exploratórios pontuais
- Testes unitários básicos das funções de serviço
- Validação visual da interface

---

## 🖥️ Ambientes de Teste

| Ambiente | Finalidade |
|---|---|
| **Desenvolvimento Local** | Testes unitários e de API executados antes de cada Pull Request |
| **Ambiente E2E (Cypress)** | Interface Web integrada ao backend local isolado |
| **Ambiente de Performance (K6)** | Scripts de Load, Stress e Soak executados em servidor dedicado |

---

## ✅ Critérios de Conclusão (Exit Criteria)

- ✅ 100% dos cenários classificados como **Crítico/Alto** na matriz PRISMA testados e aprovados
- ✅ Relatórios de Performance (K6) gerados e dentro dos *thresholds* definidos
- ✅ Nenhuma falha de segurança no fluxo de Autenticação (Login, JWT, bcrypt)
- ✅ Taxa de sucesso dos testes automatizados ≥ 95%

---

## 🔗 Links Rápidos

- [[Home]] — Visão geral do projeto
- [[Testes e Qualidade de Software]] — Política, Estratégia, Plano e Relatório de Sessão
- [[Como Executar os Testes]] — Guia prático para rodar Cypress, Supertest e K6
