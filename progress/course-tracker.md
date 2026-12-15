# Course Tracker — AI-200: Developing AI Cloud Solutions on Azure

Our own curriculum for the **Microsoft Certified: Azure AI Cloud Developer Associate** cert (exam **AI-200**).
It covers every skill in the official study guide. We learn it by building one app step by step:
a RAG agent for a made-up online store.

Status: ⬜ not started · 🟨 in progress · ✅ done

## The exam in short

| Fact | Value |
|---|---|
| Exam | AI-200 — Developing AI Cloud Solutions on Azure |
| Length and pass mark | 120 minutes · 700 out of 1000 |
| Language used | Python (the study guide lists "Python programming") |
| Renewal | Every year, with a free online assessment on Microsoft Learn |

Official links:
- Cert page: https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate/
- Study guide (the list of skills): https://aka.ms/AI200-StudyGuide
- Official course AI-200T00 (9 learning paths, 28 modules): https://learn.microsoft.com/en-us/training/courses/ai-200t00
- Free practice assessment: http://aka.ms/AI200-PA
- Exam sandbox (try the exam screens): https://go.microsoft.com/fwlink/?linkid=2226877

Not confirmed by Microsoft (checked 2026-12-02): whether AI-200 officially replaces AZ-204,
and whether the exam is still in beta. Check the cert page before you book.

## The app: Pine & Peak shop agent

**Pine & Peak Outfitters** is a made-up online store for outdoor gear (tents, jackets, boots).
Its support agent chats with customers and has five tools:

| Tool | What it does | Backed by (exam service) |
|---|---|---|
| `search_knowledge_base` | Answers policy questions (returns, shipping, warranty) with RAG | PostgreSQL + pgvector |
| `search_catalogue` | Finds products by meaning ("warm jacket for snow") | Cosmos DB vector search |
| `lookup_item` | Gets one product by SKU, e.g. `JKT-204` | Cosmos DB point read |
| `add_lead` | Saves a sales lead (e.g. a bulk order for a hiking club) | Service Bus queue → Function |
| `create_complaint_ticket` | Opens a support ticket (e.g. a broken zip) | Service Bus topic → Function, Event Grid event |

```text
Customer: "My Summit jacket's zip broke after a week. Can I return it?"
   │
   ▼
shop agent (a plain Python loop + the model)
   ├─ search_knowledge_base("return broken item")  → PostgreSQL pgvector → "Returns within 60 days..."
   ├─ lookup_item("JKT-204")                       → Cosmos DB          → Summit Jacket, warranty 2 years
   └─ create_complaint_ticket(order, "broken zip") → Service Bus topic  → Function saves the ticket
   │                                                                     → Event Grid: "TicketCreated"
   ▼
Agent: "Sorry about that. I opened ticket T-1042. The jacket has a 2-year warranty, so..."

Redis caches repeated questions and keeps the chat history.
Everything runs in containers. Secrets live in Key Vault, settings in App Configuration.
Every chat is traced end to end in Application Insights, and we read the traces with KQL.
```

**How the app grows:** in section 2, all five tools are fakes (Python lists in memory).
Each later section replaces one fake with the real Azure service. The agent loop itself does not change.

**About the agent loop:** the exam does not test agent code. We keep it small (one plain Python loop),
so the time goes to the Azure services, which the exam does test.

## The four exam areas → the parts of this course

All code lives in one package: `projects/shop_agent/`. Specs: `specs/shop_agent/`.

| Exam area (weight) | Part | What it adds to the app |
|---|---|---|
| Develop AI solutions with Azure data services (25–30%) | B | the two search tools, `lookup_item`, the cache |
| Connect to and consume Azure services (20–25%) | C | `add_lead`, `create_complaint_ticket`, the HTTP API |
| Develop containerized solutions (20–25%) | D | packaging and running the agent in Azure |
| Secure, monitor, and troubleshoot (20–25%) | E | secrets, settings, tracing, log queries |

**Why this order and not the exam's order:** the exam starts with containers.
But you need an app before you can put it in a container. So we build the agent and its data first,
then the events, then we package and ship it, then secure and watch it.

## Cost rule

**Local first, then Azure.** Each section runs first on your PC in Docker (free).
Then one short deploy to real Azure, and you delete the resource group the same day.
The `azure_cost_guard` hook makes sure only you run commands that create or delete Azure resources.

---

## Part A — Foundations

| # | Section | Microsoft Learn | Status |
|---|---|---|---|
| 1 | Azure basics: subscription, resource group, region, `az` CLI, a cost budget, how to delete everything. Signing in from Python with `DefaultAzureCredential` and managed identity (idea only). | — | 🟨 |
| 2 | The agent skeleton: a plain Python loop with the 5 tools, all **fake** (data in memory). Tests with a fake model. | — | ⬜ |

## Part B — AI data · exam area 25–30%

| # | Section | Microsoft Learn | Status |
|---|---|---|---|
| 3 | Embeddings and vector search **by hand**: 6 FAQ chunks, a list of numbers each, cosine similarity in plain Python | — | ⬜ |
| 4 | PostgreSQL: connect with Python, design the `kb_chunks` and `leads` tables, pick data types, run queries (Docker, then Azure Flexible Server) | [Build and query](https://learn.microsoft.com/en-us/training/modules/build-query-azure-database-postgresql/) | ⬜ |
| 5 | pgvector: store embeddings, similarity search, RAG with a metadata filter (`WHERE topic = 'returns'`) → real `search_knowledge_base` | [Vector search](https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-database-postgresql/) | ⬜ |
| 6 | Tune pgvector: HNSW and IVFFlat indexes, compute, memory and storage, connection pooling | [Optimize vector search](https://learn.microsoft.com/en-us/training/modules/optimize-vector-search-azure-database-postgresql/) | ⬜ |
| 7 | Cosmos DB for NoSQL: the `products` container, partition key, point read → real `lookup_item`. Queries, Request Units (RUs), indexing policies, consistency levels | [Build queries](https://learn.microsoft.com/en-us/training/modules/build-query-azure-cosmos-db/) · [Optimize](https://learn.microsoft.com/en-us/training/modules/optimize-query-performance-azure-cosmos-db/) | ⬜ |
| 8 | Cosmos DB vector search → real `search_catalogue`. Change feed processor: re-embed a product when its description changes | [Vector search](https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-cosmos-db/) | ⬜ |
| 9 | Azure Managed Redis: cache answers, expiry (TTL), invalidation, chat history; a vector index for a "semantic cache" (same question in other words) | [Data operations](https://learn.microsoft.com/en-us/training/modules/implement-data-operations-azure-managed-redis/) · [Vector storage](https://learn.microsoft.com/en-us/training/modules/implement-vector-storage-azure-managed-redis/) | ⬜ |

Exam skills covered: every bullet under "Develop AI solutions by using Azure data management services".
Course extra (not in the skills list): Redis event messaging.

## Part C — Events and Functions · exam area 20–25%

| # | Section | Microsoft Learn | Status |
|---|---|---|---|
| 10 | Service Bus: `add_lead` sends to the `leads` queue; `create_complaint_ticket` sends to the `complaints` topic with subscriptions (all tickets, urgent only). The dead-letter queue | [Service Bus](https://learn.microsoft.com/en-us/training/modules/queue-process-operations-service-bus/) | ⬜ |
| 11 | Event Grid: a custom `TicketCreated` event, filters (only `severity = high`), retries | [Event Grid](https://learn.microsoft.com/en-us/training/modules/event-driven-workflows-event-grid/) | ⬜ |
| 12 | Azure Functions: an HTTP `POST /chat` API for the agent, Service Bus triggers that save leads and tickets, bindings, configure and deploy a function app | [Functions](https://learn.microsoft.com/en-us/training/modules/build-backends-azure-functions/) | ⬜ |
| 13 | Course extras (optional): Durable Functions, and Web PubSub to stream agent replies to a browser | [Durable](https://learn.microsoft.com/en-us/training/modules/orchestrate-durable-functions/) · [Web PubSub](https://learn.microsoft.com/en-us/training/modules/real-time-ai-web-pubsub/) | ⬜ |

## Part D — Containers · exam area 20–25%

| # | Section | Microsoft Learn | Status |
|---|---|---|---|
| 14 | A minimal FastAPI app for the agent (`POST /chat`, a health check, settings from environment variables). Docker by hand (the agent API in a container), then Azure Container Registry: build, store, tag (version) images, and ACR Tasks | [ACR](https://learn.microsoft.com/en-us/training/modules/store-manage-containers-azure-container-registry/) | ⬜ |
| 15 | App Service for containers: environment variables and secrets | [App Service](https://learn.microsoft.com/en-us/training/modules/deploy-containers-azure-app-service/) | ⬜ |
| 16 | Container Apps: environments, revisions, KEDA scaling (more ticket workers when the queue grows) | [Deploy](https://learn.microsoft.com/en-us/training/modules/deploy-containers-azure-container-apps/) · [Manage](https://learn.microsoft.com/en-us/training/modules/manage-containers-azure-container-apps/) · [Scale](https://learn.microsoft.com/en-us/training/modules/scale-containers-azure-container-apps/) | ⬜ |
| 17 | AKS: deploy the agent with manifest files, then troubleshoot with logs, events and connectivity checks (AKS and Container Apps) | [Deploy](https://learn.microsoft.com/en-us/training/modules/deploy-apps-azure-kubernetes-service/) · [Configure](https://learn.microsoft.com/en-us/training/modules/configure-apps-azure-kubernetes-service/) · [Monitor](https://learn.microsoft.com/en-us/training/modules/monitor-apps-azure-kubernetes-service/) | ⬜ |

Course extras (not in the skills list): App Service sidecars, Container Apps dynamic sessions.
FastAPI stays minimal here on purpose. Deep FastAPI (auth, database migrations, workers, scaling)
goes in a separate repo later, built for the same Pine & Peak store.

## Part E — Secure and observe · exam area 20–25%

| # | Section | Microsoft Learn | Status |
|---|---|---|---|
| 18 | Key Vault: store and read the model key and DB password from Python, rotation, managed identity | [Key Vault](https://learn.microsoft.com/en-us/training/modules/manage-app-secrets-key-vault/) | ⬜ |
| 19 | App Configuration: model name, prompt version, a feature flag (turn `add_lead` on or off), Key Vault references | [App Configuration](https://learn.microsoft.com/en-us/training/modules/manage-app-settings-app-config/) | ⬜ |
| 20 | OpenTelemetry: trace one chat across the agent, a tool, the queue and the function (Application Insights) | [OpenTelemetry](https://learn.microsoft.com/en-us/training/modules/instrument-app-opentelemetry/) | ⬜ |
| 21 | KQL: queries over logs and metrics (slow tools, failed tickets, tokens per chat) | [Logs and metrics](https://learn.microsoft.com/en-us/training/modules/analyze-telemetry-logs-metrics/) | ⬜ |

## Part F — Capstone and exam

| # | Section | Microsoft Learn | Status |
|---|---|---|---|
| 22 | Capstone: the full Pine & Peak shop agent, deployed end to end, then deleted | — | ⬜ |
| 23 | Exam prep: practice assessment, exam sandbox, fix weak areas, book the exam | [Practice assessment](http://aka.ms/AI200-PA) | ⬜ |
