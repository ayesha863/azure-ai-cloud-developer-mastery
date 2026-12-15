<div align="center">

# Azure AI Cloud Developer Mastery

**Building a RAG shop agent on Azure — vector search, queues, Functions, containers,
secrets and tracing — on the way to exam AI-200.**

[![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Azure](https://img.shields.io/badge/Azure-AI--200-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate/)
[![Docker](https://img.shields.io/badge/Docker-local%20first-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9)](https://docs.astral.sh/uv/)
[![Tests](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)](tests/)

[The agent](#-the-agent-pine--peak-shop-assistant) ·
[Exam map](#-exam-map) ·
[Quick start](#-quick-start) ·
[How this repo is built](#-how-this-repo-is-built) ·
[Learning notes](#-learning-notes)

<sub>A personal learning project.</sub>

</div>

---

## 🏔️ The agent: Pine & Peak shop assistant

**Pine & Peak Outfitters** is a made-up online store for outdoor gear.
Its support agent answers customers and has five tools, each backed by an Azure service:

| | Tool | What it does | Azure service |
|:---:|---|---|---|
| 📚 | `search_knowledge_base` | Answers policy questions (returns, shipping, warranty) with RAG | PostgreSQL + pgvector |
| 🧭 | `search_catalogue` | Finds products by meaning ("warm jacket for snow") | Cosmos DB vector search |
| 🔎 | `lookup_item` | Gets one product by SKU, e.g. `JKT-204` | Cosmos DB point read |
| 🤝 | `add_lead` | Saves a sales lead (a bulk order for a hiking club) | Service Bus queue → Function |
| 🎫 | `create_complaint_ticket` | Opens a support ticket (a broken zip) | Service Bus topic → Function, Event Grid |

```text
Customer: "My Summit jacket's zip broke after a week. Can I return it?"
   → search_knowledge_base   PostgreSQL pgvector   "Returns within 60 days..."
   → lookup_item("JKT-204")  Cosmos DB             Summit Jacket, 2-year warranty
   → create_complaint_ticket Service Bus topic     ticket T-1042, a Function saves it
Agent: "Sorry about that. I opened ticket T-1042. The jacket has a 2-year warranty, so..."
```

The agent starts with five **fake** tools in plain Python.
Each section of the course swaps one fake for the real Azure service.

## 🗺️ Exam map

All code is in [`projects/shop_agent/`](projects/). Each part of the course covers one exam area.

| | Part | What it adds to the agent | Exam weight |
|:---:|---|---|:---:|
| 🧠 | B — AI data | the two search tools, `lookup_item`, a Redis cache | 25–30% |
| 📨 | C — Events and Functions | `add_lead`, `create_complaint_ticket`, the HTTP API | 20–25% |
| 📦 | D — Containers | the agent in Container Registry, App Service, Container Apps, AKS | 20–25% |
| 🔐 | E — Secure and observe | Key Vault, App Configuration, OpenTelemetry, KQL | 20–25% |

The full 23-section curriculum, mapped to the exam skills: [`progress/course-tracker.md`](progress/course-tracker.md).
New to these words? See the [glossary](GLOSSARY.md).

## 🚀 Quick start

You need:
- **Python 3.13** and **[uv](https://docs.astral.sh/uv/)**
- **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** — every service runs locally first
- **[Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)** (`az`) and an Azure subscription — for the Azure steps
- **[Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local)** (`func`) — from Part C

```bash
git clone https://github.com/ayesha863/azure-ai-cloud-developer-mastery
cd azure-ai-cloud-developer-mastery

cp .env.example .env      # then fill in your own values
uv sync                   # install dependencies
uv run pytest             # run the tests
```

> **Cost:** everything runs in Docker first, for free. Each Azure step ends with
> `az group delete --name rg-pine-peak`, so nothing keeps running and costing money.

## 🛠️ How this repo is built

Every feature is learned, then planned, then coded, following Anthropic's
[AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).
Each step writes a file, and each file is approved before the next step starts.

```text
lesson  →  intent.md  →  spec.md  →  plan.md  →  build  →  tested
 learn      what/why     behavior    files+proof   code     proof in plan.md
```

```text
.
├── projects/shop_agent/ # the RAG shop agent, built up section by section
├── lessons/             # one lesson note per curriculum section
├── specs/               # intent → spec → plan for every feature
├── tests/               # repo-level tests (the hooks)
├── progress/            # learning diary and curriculum tracker
└── GLOSSARY.md          # every key term, in 2-3 simple lines
```

## 📚 Learning notes

| | |
|---|---|
| 📘 Curriculum | [`progress/course-tracker.md`](progress/course-tracker.md) |
| 📝 Lesson notes | [`lessons/`](lessons/) |
| 📖 Glossary | [`GLOSSARY.md`](GLOSSARY.md) |
| 📅 Learning diary | [`progress/log.md`](progress/log.md) |
| 🎓 Exam | [Study guide](https://aka.ms/AI200-StudyGuide) · [Course AI-200T00](https://learn.microsoft.com/en-us/training/courses/ai-200t00) · [Practice assessment](http://aka.ms/AI200-PA) |
| 🧪 How we work | [AI-native SDLC playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook) |

---

<div align="center">
<sub>Built while learning, by <a href="https://github.com/ayesha863">ayesha863</a>.</sub>
</div>
