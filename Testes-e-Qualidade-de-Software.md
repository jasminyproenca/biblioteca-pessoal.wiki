# 🧪 Testes e Qualidade de Software

Esta página centraliza toda a documentação formal de qualidade do projeto **Gestão de Biblioteca Pessoal**, organizada seguindo as boas práticas do padrão **ISO/IEC 29119** e a metodologia **Ágil**.

A qualidade não é uma fase — é uma responsabilidade contínua que permeia todo o ciclo de vida do desenvolvimento.

---

## 📐 Visão Geral da Estratégia de Qualidade

| Nível de Teste | Ferramenta | Escopo |
|---|---|---|
| Unidade (Componente) | Mocha + Chai | Funções e serviços isolados da API |
| Integração | Supertest + Mocha | Endpoints da API com banco em memória |
| E2E (Sistema) | Cypress | Fluxos completos do usuário no Frontend |
| Performance | K6 | Carga, stress e picos de requisição na API |

### Tech Stack de Qualidade
- **Cypress** — Testes E2E da interface web
- **Mocha + Supertest** — Testes de integração da API
- **K6** — Testes de performance e carga
- **Mochawesome** — Geração de relatórios HTML

---

## 📄 1. Política de Testes

A **Política de Testes** define os objetivos estratégicos, responsabilidades e normas que orientam o ciclo de qualidade do projeto. Ela serve como o guia mestre para todas as atividades de teste, estabelecendo que a qualidade é responsabilidade de todos os envolvidos.

### O que a Política cobre:
- 🎯 Objetivos e metas de qualidade do projeto
- 👥 Papéis e responsabilidades na equipe de qualidade
- 📏 Padrões e normas adotados (ISO 29119)
- 🤖 Diretrizes para uso de automação e IA como acelerador estratégico
- 📊 Indicadores de sucesso e métricas de acompanhamento

### 📎 Documento Anexo
> **➡️ [Política de Testes - Biblioteca Pessoal.pdf](https://github.com/user-attachments/files/27323804/Politica.de.Testes.-.Biblioteca.Pessoal.pdf)**


---

## 📄 2. Estratégia Organizacional de Testes

A **Estratégia Organizacional** descreve de forma detalhada como os testes são planejados e executados em todos os níveis do projeto, seguindo o padrão **ISO/IEC 29119-3**.

### O que o documento cobre:
1. **Introdução e Escopo** — Foco nos testes do Monorepo (API, Frontend e Performance)
2. **Níveis de Teste** — Unidade, Integração, E2E e Aceite
3. **Tipos de Teste** — Funcionais (CRUD, fluxos de autenticação) e Não Funcionais (Performance com K6)
4. **Ferramentas e Automação** — Mapeamento completo do Tech Stack de qualidade
5. **Ambientes de Teste** — Local, Staging (CI/CD) e Produção
6. **Critérios de Entrada/Saída** — Regras para início e encerramento dos testes por Sprint
7. **Gestão de Incidentes (Bugs)** — Ciclo de vida: Severidade × Prioridade
8. **Métricas** — Cobertura, densidade de defeitos e taxa de sucesso dos testes automatizados

### 📎 Documento Anexo
> **➡️ [Estratégia Organizacional - Biblioteca Pessoal.pdf](https://github.com/user-attachments/files/27323839/Estrategia.Organizacional.-.Biblioteca.Pessoal.pdf)**


---


## 📄 3. Plano e Estratégia de Testes no Contexto Ágil

O **Plano de Testes Ágil** detalha como as atividades de teste são integradas às sprints do projeto, garantindo entregas contínuas com qualidade. Ao contrário de planos tradicionais, este documento é vivo e atualizado a cada ciclo de desenvolvimento.

### O que o documento cobre:
- 🗓️ **Planejamento por Sprint** — Quais funcionalidades serão testadas em cada ciclo
- ✅ **Critérios de Aceite por User Story** — Condições para considerar uma história pronta
- 🔄 **Ciclo de Feedback** — Como os resultados dos testes retroalimentam o desenvolvimento
- 🧩 **Matriz de Rastreabilidade** — Mapeamento entre User Stories e casos de teste
- 🚀 **Estratégia de Regressão** — Como garantir que novas entregas não quebram funcionalidades existentes
- 🤝 **Definição de Pronto (DoD)** — Critérios globais aplicados a toda a equipe

### 📎 Documento Anexo
> **➡️ [Plano e Estratégia de Testes - Biblioteca Pessoal.pdf](https://github.com/user-attachments/files/27323863/Plano.e.Estrategia.de.Testes.-.Biblioteca.Pessoal.pdf)**


---

## 📄 4. Relatório de Sessão de Testes

O **Relatório de Sessão** documenta os resultados das execuções de teste realizadas, evidenciando o status de qualidade do sistema em um determinado momento. Segue a técnica de **Session-Based Test Management (SBTM)**.

### O que o documento registra:
- 📋 **Missão da Sessão** — Objetivo e escopo da rodada de testes
- ⏱️ **Duração e Esforço** — Tempo investido em cada tipo de teste
- ✅ **Testes Executados** — Lista de casos e cenários cobertos
- 🐛 **Bugs Encontrados** — Relação de defeitos com severidade e prioridade
- 📈 **Métricas da Sessão** — Taxa de aprovação, cobertura, tempo de resposta (K6)
- 🔍 **Observações e Riscos** — Áreas de atenção identificadas
- 📌 **Próximos Passos** — Recomendações para a próxima sprint ou sessão

### 📎 Documento Anexo
> **➡️ [Relatório de Sessão - Biblioteca Pessoal.pdf](#)**
> *(Substituir `#` pelo link do arquivo anexado no GitHub)*

---

## 🔄 Ciclo de Vida de um Bug

```
Encontrado → Reportado → Triagem (Severidade x Prioridade) → Em Desenvolvimento → Correção → Re-teste → Fechado
```

| Severidade | Descrição |
|---|---|
| 🔴 Crítico | Sistema inoperável, perda de dados |
| 🟠 Alto | Funcionalidade principal comprometida |
| 🟡 Médio | Funcionalidade com comportamento inesperado, mas com alternativa |
| 🟢 Baixo | Problema estético ou de usabilidade menor |

---

## 📊 Métricas de Qualidade

| Métrica | Meta |
|---|---|
| Cobertura de testes E2E (fluxos críticos) | ≥ 80% |
| Taxa de sucesso dos testes automatizados | ≥ 95% |
| Tempo de resposta médio da API (K6) | < 500ms |
| Taxa de erro sob carga normal | < 1% |
| Bugs críticos em produção | 0 |

---

## 🔗 Links Rápidos

- [[Home]] — Visão geral do projeto
- [[Sistema Biblioteca Pessoal]] — Épico principal
- [[User Story 1 — Cadastro e Login]]
- [[User Story 2 — Gerenciar Livros]]
- [[User Story 3 — Gerenciar Wishlist]]
