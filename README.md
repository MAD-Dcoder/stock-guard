# 📦 StockGuard — Controle de Estoque Atômico

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

> Sistema de gerenciamento de estoque e pedidos desenvolvido em **C# (.NET 10)** e **React + TypeScript**, projetado para eliminar **condições de corrida (*race conditions*)**, garantir **idempotência** em retries e assegurar **consistência transacional (ACID)** em compras simultâneas.

### 🌐 Acesso ao Vivo
* **Aplicação Web (Vercel):** [stock-guard-one.vercel.app](https://stock-guard-one.vercel.app)
* **API & Documentação Swagger (Render):** [stock-guard-api.onrender.com/swagger](https://stock-guard-api.onrender.com/swagger)
* **Health Check (PostgreSQL):** [stock-guard-api.onrender.com/health](https://stock-guard-api.onrender.com/health)

> *(Nota: a API roda no plano gratuito do Render, então o primeiro acesso após inatividade pode levar ~30s para acordar — o painel exibe feedback de inicialização em paralelo com o `/health`.)*

---

## 📐 Arquitetura da Solução

```mermaid
graph TD
    A["Front-end React + TS<br/>(Vercel)"] -->|"HTTP / Idempotency-Key"| B["API .NET 10<br/>Clean Architecture (Render)"]
    B -->|"Transação ACID<br/>Update Atômico + CHECK"| C[("PostgreSQL 16<br/>Docker / Supabase")]
    D["GitHub Actions CI"] -->|"Service Postgres 16 +<br/>xUnit Integration Tests"| B
```

---

## ⚡ O Problema Resolvido

Em um e-commerce ingênuo, se há **apenas 1 unidade** de um produto em estoque e dois clientes tentam comprar ao mesmo tempo:
1. A requisição **A** lê `estoque = 1` (ok).
2. A requisição **B** lê `estoque = 1` (ok).
3. Ambas aprovam a compra → ***overselling*** (2 vendas confirmadas para 1 produto físico).

### Como o StockGuard resolve na prática
* **Atualização atômica condicional no PostgreSQL:** O decremento só acontece via SQL condicional (`WHERE Id = @id AND StockQuantity >= @qty`) dentro de transação ACID + *constraint* física `CK_products_stock_non_negative`.
* **Idempotência de pedidos (`Idempotency-Key`):** Retries por falha de rede ou duplo clique retornam o pedido original (validando compatibilidade do *payload*) sem baixar o estoque novamente.
* **Cancelamento com estorno atômico & Auditoria:** Transição segura `Confirmed → Cancelled` devolvendo o saldo e gravando trilha imutável em `stock_movements`.

---

## 🧠 Decisões Técnicas & Trade-offs (ADRs)

### 1. Controle de Concorrência: Update Atômico no PostgreSQL vs. Leitura-e-Gravação / Lock Otimista / Fila
- **Problema:** Impedir estoque negativo e venda duplicada da última unidade quando múltiplos compradores atingem `POST /api/orders` simultaneamente.
- **Alternativas consideradas:** Padrão *check-then-act* na aplicação C# (vulnerável a corrida); controle otimista por `RowVersion` (exige loop de retry manual na API); ou enfileiramento assíncrono via RabbitMQ / Amazon SQS.
- **Decisão e motivo:** Optei por **update atômico condicional direto no PostgreSQL** (`ExecuteUpdateAsync` com predicado `StockQuantity >= request.Quantity`) dentro de transação explícita, respaldado por `HasCheckConstraint("\"StockQuantity\" >= 0")` no `StockGuardDbContext`.
- **Trade-off:** A serialização da escrita no mesmo produto fica acoplada a uma única instância primária relacional (para *flash sales* de milhares de pedidos/s no mesmo SKU, o caminho natural seria particionamento de estoque ou fila dedicada), em troca de **resposta síncrona imediata (`201 Created` vs `409 Conflict`) e simplicidade operacional sem broker externo**.

### 2. Idempotência: Índice Único no PostgreSQL vs. Redis / Memória da API
- **Problema:** Evitar pedidos duplicados caso o cliente ou proxy reenvie a mesma requisição após timeout/instabilidade de rede, inclusive sob corrida simultânea com a mesma chave.
- **Alternativas consideradas:** Cache em memória (`ConcurrentDictionary` — falha com múltiplos containers/restarts) ou camada separada no Redis.
- **Decisão e motivo:** Armazenei `IdempotencyKey` na própria tabela `orders` com **índice único** (`IsUnique()`), verificando previamente e também tratando corrida no `SaveChangesAsync` (`PostgresErrorCodes.UniqueViolation`) com validação de divergência de payload (`EnsureIdempotentPayloadMatches`).
- **Trade-off:** A tabela `orders` mantém o histórico da coluna de idempotência ao longo do tempo (resolvível no futuro com *TTL* ou limpeza periódica), em troca de **atomicidade compartilhada com o pedido na mesma transação ACID sem precisar manter Redis**.

### 3. Arquitetura Back-End: Clean Architecture (4 camadas) vs. Controllers acoplados ao DbContext
- **Problema:** Separar regras de domínio de estoque/pedidos, contratos de entrada/saída e persistência PostgreSQL mantendo tratamento consistente de erros HTTP.
- **Alternativas consideradas:** Estrutura enxuta em 1 único projeto com Controllers acessando diretamente o EF Core.
- **Decisão e motivo:** Estruturei a solução em **4 projetos** (`StockGuard.Domain`, `StockGuard.Application`, `StockGuard.Infrastructure` e `StockGuard.Api`), com exceções de domínio (`DomainException`, `ConflictException`, `InsufficientStockException`) mapeadas centralmente no `ExceptionHandlingMiddleware`.
- **Trade-off:** Mais arquivos, interfaces (`IStockService`) e DTOs para um domínio inicialmente enxuto, em troca de **testabilidade isolada de regras puras e evolução limpa caso o storage ou mensageria cresça**.

### 4. Estratégia de Testes: Integração contra PostgreSQL 16 Real vs. InMemoryDatabase / Mocks
- **Problema:** `UseInMemoryDatabase` do EF Core **não** executa bloqueio transacional real de linha, **não** aplica `CHECK` constraints e **não** executa `ExecuteUpdateAsync` relacional com semântica fiel ao Postgres. Testar concorrência em memória daria um falso senso de segurança.
- **Alternativas consideradas:** Usar apenas testes unitários com mocks de serviço ou `InMemoryDatabase`.
- **Decisão e motivo:** Mantive **4 testes unitários** de domínio (`StockGuard.UnitTests`) combinados a **4 testes reais de integração** (`StockGuard.IntegrationTests` com `WebApplicationFactory<Program>`) disparando 10 compras paralelas (`Task.WhenAll`) contra um **PostgreSQL 16 em Docker** no ambiente local e como *service container* no **GitHub Actions** (`ci.yml`).
- **Trade-off:** A suíte de integração requer Docker/Postgres ativo e leva alguns segundos a mais para rodar migrations reais, em troca de **validação real de *row locks*, *constraints* SQL, *rollback* e idempotência**.

### 5. Stack Front-End, Banco Gerenciado & Deploy: React + TypeScript (Vercel) + API Docker (Render) + Supabase
- **Problema:** Oferecer uma interface operacional limpa com **Lab de Concorrência** visual no navegador, deploy automatizado e baixo custo de hospedagem para demonstração pública.
- **Alternativas consideradas:** Razor Pages / Blazor ou VM única gerenciada manualmente via SSH.
- **Decisão e motivo:** Front-end em **React + TypeScript (Vite)** publicado na **Vercel** (edge CDN + build tipado), API **.NET 10** empacotada em **Docker** no **Render**, conectada ao **PostgreSQL (Supabase — São Paulo)** via *Session Pooler IPv4* (e **Docker Compose** local subindo API + Postgres em 1 comando).
- **Trade-off:** O plano gratuito do Render sofre *cold start* de ~30s após ociosidade (exibido de forma transparente na barra de status integrada ao `GET /health`), em troca de **custo R$ 0 em produção contínua e reprodução fiel do ambiente Linux via Docker**.

---

## 🛠️ Tecnologias Utilizadas

* **Back-end:** C#, .NET 10, ASP.NET Core Web API, Entity Framework Core, Npgsql, Swagger/OpenAPI
* **Front-end:** React, TypeScript, Vite, Lucide React
* **Banco de Dados:** PostgreSQL 16 (`CHECK` constraints, índices únicos, transações ACID)
* **Qualidade & DevOps:** xUnit, `WebApplicationFactory`, Docker & Docker Compose, GitHub Actions CI, Render, Vercel, Supabase

---

## 🚀 Como Executar Localmente

### Pré-requisitos
* [.NET 10 SDK](https://dotnet.microsoft.com/)
* [Node.js 20+](https://nodejs.org/)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 1. Clonar e configurar variáveis de ambiente
```bash
git clone https://github.com/MAD-Dcoder/stock-guard.git
cd stock-guard
cp .env.example .env
```

### 2. Subir tudo com 1 comando (PostgreSQL + API)
```bash
docker compose up -d
```
A API aplica as *migrations* automaticamente e popula **4 produtos iniciais** (`DbSeeder`, incluindo 1 item com estoque `1` para testar concorrência). Swagger disponível em `http://localhost:5002/swagger`.

### 3. Executar localmente sem container na API (opcional)
```bash
docker compose up -d postgres

cd backend
dotnet run --project src/StockGuard.Api
```

### 4. Executar o Front-end (React + TypeScript)
```bash
cd frontend
npm install
npm run dev
```

---

## 🔌 Principais Endpoints

* `GET /health` — Health check real validando conexão com o PostgreSQL (`CanConnectAsync`)
* `GET /api/products` · `POST /api/products` · `POST /api/products/{id}/restock`
* `GET /api/orders` · `POST /api/orders` *(suporta header `Idempotency-Key`)* · `POST /api/orders/{id}/cancel` *(estorno atômico)*
* `GET /api/movements` — Trilha imutável de auditoria de movimentações

---

## 🧪 Como Executar os Testes

```bash
# Requer PostgreSQL rodando na ConnectionString configurada (ex: docker compose up -d postgres)
cd backend
dotnet test StockGuard.slnx
```
Os **8 testes** (`4` unitários + `4` de integração reais no PostgreSQL) validam regras de domínio, compras simultâneas concorrentes (`201` vs `409 Conflict`), idempotência via `Idempotency-Key` e cancelamento atômico com estorno.

---

## ⚠️ Limitações Conhecidas

* **Escala de escrita em único nó:** O controle de concorrência utiliza transação e atualização atômica diretamente no PostgreSQL, adequado para volumes pequenos e médios; para altíssima concorrência (ex.: *flash sales* globais), seria necessário evoluir para particionamento de estoque ou fila dedicada (ex.: RabbitMQ / SQS).
* **Autenticação:** Nesta versão focada em consistência transacional de estoque e pedidos, não há fluxo completo de autenticação JWT de usuários.
* **Pagamentos:** O registro do pedido simula a confirmação de compra sem integração com gateway externo.
