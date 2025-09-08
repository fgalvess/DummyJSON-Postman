# DummyJSON

## 1) Objetivo
Validar **CRUD de Products e Users** na API DummyJSON, cobrindo fluxos **positivos** e **negativos**, com checagens de **SLA** e geração automática de **massa única** por execução.

## 2) Escopo
- **Products**
  - Create (`POST /products/add`) – válido e inválidos
  - Read (`GET /products/:id`) – existente e inexistente
  - Update (`PUT /products/:id`) – existente e inexistente
  - Delete (`DELETE /products/:id`) – existente e inexistente
- **Users**
  - Create (`POST /users/add`) – válido e inválidos
  - Read (`GET /users/:id`) – existente e inexistente
  - Update (`PUT /users/:id`) – existente e inexistente
  - Delete (`DELETE /users/:id`) – existente e inexistente

> **Observação de produto/usuário “existente”:** Para leituras/atualizações de referência (ex.: `GET /products/1`), foram usados **IDs fixos** que a API já possui. Para exclusões encadeadas, quando aplicável, o ID retornado é armazenado em variável de coleção.

## 3) Ferramentas e organização
- **Postman** (coleção `DummyJSON - CRUD (Users & Products)`)
- **Variáveis de coleção**:
  - `{{baseUrl}} = https://dummyjson.com`
  - `{{ts}}` (timestamp para valores únicos)
  - `{{productId}}`, `{{userId}}` (preenchidos após “Create”)
  - `{{maxTimeoutMs}} = 10000` (SLA)
- **Pré-request script**: seta `{{ts}}` a cada execução.
- **Tests tab**: assertions de **status**, **corpo** e **SLA** (`pm.response.responseTime < {{maxTimeoutMs}}`).

## 4) Estratégia de dados
- **Unicidade** via `{{ts}}` em campos como `title`, `firstName`, `email`.
- **Encadeamento**: após criar, salva `id` em `{{productId}}`/`{{userId}}` para operações subsequentes.
- **IDs conhecidos** (ex.: `1`, `10`, `200`) usados para leituras/atualizações não dependentes de criação.

## 5) Comportamentos conhecidos / limitações
- **DummyJSON não persiste** o recurso criado em alguns endpoints (ex.: `POST /products/add`).
  - Consequência: **`GET /products/:id` do ID recém criado pode retornar 404**.
  - Mitigação: leituras/atualizações usam **IDs fixos existentes**; quando encadeado, o teste aceita a possibilidade de **404** e registra no console.
- **Validações de payload** são **flexíveis**: a API pode aceitar dados “inválidos” e responder 200/201.
  - Mitigação: testes negativos usam assert **flexível** (aceitam 200/201/400/422) + **log** explicativo no console.

## 6) Sequenciamento recomendado
1. **Create (válidos)** de Products/Users → popular `{{productId}}`/`{{userId}}`.
2. **Reads**: usar IDs fixos (ex.: `1`) para validação consistente.
3. **Updates**: usar um ID fixo existente para validar comportamento de sucesso e um inexistente para 404.
4. **Deletes**: se usar o `id` criado, lembrar que a API pode responder 200/204 mesmo em inexistentes; registrar no console.

## 7) Como executar
- **Postman**: importar a coleção e executar as pastas **Products CRUD** e **Users CRUD** na ordem indicada.
