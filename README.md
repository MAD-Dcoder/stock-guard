# 📦 StockGuard — Controle de Estoque Atômico

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

> Sistema de gerenciamento de estoque e pedidos desenvolvido em **C# (.NET 10)** e **React + TypeScript**, projetado para eliminar **condições de corrida (*race conditions*)**, garantir **idempotência** em retries e assegurar **consistência transacional (ACID)** em compras simultâneas.

🌐 **Aplicação em produção (Vercel):** [stock-guard-one.vercel.app](https://stock-guard-one.vercel.app) · **API Swagger (Render):** [stock-guard-api.onrender.com/swagger](https://stock-guard-api.onrender.com/swagger) · **Health Check:** [stock-guard-api.onrender.com/health](https://stock-guard-api.onrender.com/health)

---

## 🎯 Origem, Propósito & Estágio do Projeto

* **Por que foi idealizado:** Nascido como projeto focado em **princípios fundamentais de Engenharia de Back-end** além de um CRUD tradicional — idealizado para estudar, testar e provar na prática problemas reais de sistemas transacionais: *race conditions*, *overselling*, idempotência em requisições repetidas, estorno atômico e trilha imutável de auditoria.
* **Por que esta stack:** Escolhi **C# / .NET 10** com **PostgreSQL 16** para exercer atualização atômica condicional em SQL, *constraints* físicas no banco e Clean Architecture em 4 camadas, somados a um front-end em **React + TypeScript** com **Lab de Concorrência (`Promise.all`)** para visualizar o comportamento de 10 compras simultâneas no navegador.
* **Estágio atual & intenção:** **v1.0 finalizada e publicada em nuvem** (Vercel + Render + Supabase + CI com PostgreSQL 16 real), mantida como referência técnica aberta de portfólio e base de estudo para concorrência em banco relacional.

---

## 📐 Arquitetura da Solução

```mermaid
graph TD
    A["Front-end React + TS<br/>(Vercel + Lab Promise.all)"] -->|"HTTP / Idempotency-Key"| B["API .NET 10<br/>Clean Architecture (Render)"]
    B -->|"Transação ACID<br/>Update Atômico + CHECK"| C[("PostgreSQL 16<br/>Docker / Supabase")]
    D["GitHub Actions CI"] -->|"Service Postgres 16 +<br/>xUnit Integration Tests"| B
```

### ⚡ O Problema Resolvido na Prática
Em um fluxo ingênuo (*check-then-act*), se há **apenas 1 unidade** em estoque e dois clientes compram ao mesmo tempo, ambos leem `estoque = 1` e confirmam a venda (**overselling**). O **StockGuard** resolve isso combinando:
* **Atualização atômica condicional no PostgreSQL:** `WHERE Id = @id AND StockQuantity >= @qty` dentro de transação ACID + *constraint* `CK_products_stock_non_negative`.
* **Idempotência de pedidos (`Idempotency-Key`):** Retries de rede ou duplo clique retornam o pedido original validando compatibilidade de payload sem debitar duas vezes.
* **Cancelamento com estorno atômico & Auditoria:** Transição `Confirmed → Cancelled` devolvendo saldo e gravando trilha imutável em `stock_movements`.

---

## 🛠️ Tecnologias & Recursos Principais

### ⚙️ Back-end (`backend/` — Clean Architecture em 4 camadas)
* **C# / .NET 10:** `StockGuard.Domain`, `StockGuard.Application`, `StockGuard.Infrastructure` e `StockGuard.Api`.
* **Entity Framework Core & Npgsql:** `ExecuteUpdateAsync`, índice único de `IdempotencyKey`, `CHECK` constraints e tratamento de exceções via `ExceptionHandlingMiddleware`.
* **Endpoints principais:** `/health` (`CanConnectAsync`), `/api/products` (`restock`), `/api/orders` (`POST` idempotente + `cancel` com estorno) e `/api/movements` (auditoria imutável).

### 🎨 Front-end (`frontend/`)
* **React + TypeScript (Vite):** Painel operacional limpo, **Lab de Concorrência** disparando requisições paralelas via `Promise.all`, indicador de wake-up da API e aba de Auditoria de Movimentações.

---

## 🧪 Testes, Validação & Qualidade

| Camada | Escopo | Quantidade | O que valida |
| --- | --- | --- | --- |
| **Unit Tests** (`StockGuard.UnitTests`) | Regras puras de domínio e estoque | **4 testes** | Entidades, invariantes de quantidade e exceções tipadas |
| **Integration Tests** (`StockGuard.IntegrationTests`) | `WebApplicationFactory<Program>` contra **PostgreSQL 16 real** | **4 testes** | 10 compras paralelas (`201 Created` vs `409 Conflict`), idempotência concorrente e estorno atômico |
| **Pipeline CI** (`.github/workflows/ci.yml`) | Service Container `postgres:16-alpine` + build TypeScript/Vite | Automático | Build e execução completa da suíte em todo `push`/`PR` para `main` |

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
- **Decisão e motivo:** Mantive **4 testes unitários** de domínio (`StockGuard.UnitTests`) combinados a **4 testes reais de integração** (`StockGuard.IntegrationTests`) disparando 10 compras paralelas (`Task.WhenAll`) contra um **PostgreSQL 16 em Docker** no ambiente local e como *service container* no **GitHub Actions** (`ci.yml`).
- **Trade-off:** A suíte de integração requer Docker/Postgres ativo e leva alguns segundos a mais para rodar migrations reais, em troca de **validação real de *row locks*, *constraints* SQL, *rollback* e idempotência**.

### 5. Stack Front-End, Banco Gerenciado & Deploy: React + TypeScript (Vercel) + API Docker (Render) + Supabase
- **Problema:** Oferecer uma interface operacional limpa com **Lab de Concorrência** visual no navegador, deploy automatizado e baixo custo de hospedagem para demonstração pública.
- **Alternativas consideradas:** Razor Pages / Blazor ou VM única gerenciada manualmente via SSH.
- **Decisão e motivo:** Front-end em **React + TypeScript (Vite)** publicado na **Vercel**, API **.NET 10** empacotada em **Docker** no **Render**, conectada ao **PostgreSQL (Supabase — São Paulo)** via *Session Pooler IPv4* e empacotada localmente com **Docker Compose** (subindo Banco + API + Front em 1 comando).
- **Trade-off:** O plano gratuito do Render sofre *cold start* de ~30s após ociosidade (exibido na barra de status integrada ao `GET /health`), em troca de **custo zero em produção e ambiente local 100% reproduzível via Docker**.

---

## 🚀 Como Executar Localmente

### Opção 1 — 1 único comando com Docker (Recomendado)
Suba **PostgreSQL 16 + API .NET 10 + Front-End React** em container com apenas um comando (sem instalar `.NET SDK`, `Node.js` ou PostgreSQL na máquina):

```bash
git clone https://github.com/MAD-Dcoder/stock-guard.git
cd stock-guard
docker compose up -d --build
```

A API aplica as *migrations* automaticamente e popula **4 produtos iniciais** (`DbSeeder`, incluindo 1 item com estoque `1` para testar concorrência no Lab).
* **Aplicação Web (Front-end):** `http://localhost:5173`
* **API & Swagger:** `http://localhost:5002/swagger` · **Health check:** `http://localhost:5002/health`

### Opção 2 — Rodar localmente para desenvolvimento / testes
```bash
# 1. Subir apenas o PostgreSQL no Docker
docker compose up -d postgres

# 2. Rodar os 8 testes (4 unitários + 4 integração contra Postgres) ou a API
cd backend
dotnet test StockGuard.slnx
dotnet run --project src/StockGuard.Api

# 3. Em outro terminal, rodar o Front-end (React + TypeScript)
cd frontend
npm install
npm run dev
```

---

## 🗺️ Estágio Atual, Roadmap & Limitações Conhecidas

* **Estágio atual:** v1.0 concluída e online para validação interativa de concorrência, idempotência e estorno.
* **Próximos passos sugeridos (v2):** Autenticação multi-usuário por perfil, particionamento ou fila assíncrona para SKUs de altíssima contenção e observabilidade distribuída (OpenTelemetry).
* **Limitações conhecidas:**
  * **Escala de escrita em único nó:** O lock atômico serializa writes no mesmo SKU diretamente no PostgreSQL, ideal para médio porte; em *flash sales* extremas exigiria fila dedicada (RabbitMQ / SQS).
  * **Autenticação e Pagamento:** Esta versão foca exclusivamente nas invariantes transacionais de estoque e pedidos, sem gateway de pagamento externo ou JWT de cliente final.
