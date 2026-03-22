# 🤖 Agentic Solutions

> **6 production-ready Golden Stack blueprints** for enterprise AI agents — select, configure, and deploy in minutes.

---

## 🗺️ Choose Your Stack

| # | Blueprint | Best For | Inference | Cost |
|---|---|---|---|---|
| 1 | [🔒 Sovereign Specialist](./sovereign-specialist/) | Public sector, air-gapped | vLLM / NVIDIA NIM local | Server hardware |
| 2 | [🛡️ Secure Operator](./secure-operator/) | Code execution, financial data | vLLM + OpenClaw/OpenShell | GPU server |
| 3 | [☁️ Azure Enterprise](./azure-enterprise/) | ENS Alto, banking, IBEX35 | Azure AI Foundry GPT-4o | Azure pay-per-use |
| 4 | [🏭 Agent Factory](./agent-factory/) | Multi-agent HITL workflows | o3-mini + GPT-4o-mini | OpenAI API |
| 5 | [⚡ Edge & Low-Cost](./edge-lowcost/) | SMBs, startups | Ollama (Llama 3.1) | ~$0/month |
| 6 | [🎨 Multimodal RAG](./multimodal-rag/) | PDFs, images, scanned docs | GPT-4o Vision / Qwen2-VL | API or GPU |

---

## 🚀 CLI Selector — Get Started in 60 Seconds

The **`cli/`** tool runs a short discovery questionnaire, scores each stack against your requirements, and scaffolds a project instantly.

```bash
# Install the CLI
cd cli
uv sync
source .venv/bin/activate   # or: .venv\Scripts\activate (Windows)

# Run the selector
python main.py

# Or: list all stacks without questionnaire
python main.py --list

# Or: force a specific stack
python main.py --stack azure-enterprise
```

The CLI will:
1. 🎯 Ask 8 questions about your requirements (data residency, compliance, budget, etc.)
2. 📊 Score each stack and show a ranked leaderboard
3. 🏭 Clone the template repository to your working directory
4. ⚙️ Generate `.env` and `config.yaml` from your inputs
5. 📋 Print next steps to go from zero to running in minutes

---

## 📁 Project Structure

```
agentic-solutions/
├── cli/                          ← Stack selector CLI tool
│   ├── main.py                   ← Entry point + questionnaire + scoring
│   ├── config_generator.py       ← .env and config.yaml generator
│   └── pyproject.toml            ← uv-managed deps (questionary, rich)
│
├── sovereign-specialist/         ← Blueprint #1
├── secure-operator/              ← Blueprint #2
├── azure-enterprise/             ← Blueprint #3
├── agent-factory/                ← Blueprint #4
├── edge-lowcost/                 ← Blueprint #5
└── multimodal-rag/               ← Blueprint #6
```

### Each blueprint contains:

```
template-name/
├── .env.example            ← All environment variables with docs
├── config.yaml.example     ← Full application behaviour config
├── docker-compose.yml      ← Complete local stack
├── Makefile                ← make up, make test, make dev, ...
├── pyproject.toml          ← uv-managed Python dependencies
├── .gitignore
├── README.md               ← Architecture + Quick Start + Config docs
├── ARCHITECTURE.md         ← ADR and detailed design decisions
├── src/
│   ├── agents/             ← Agent definitions
│   ├── tools/              ← Tool implementations
│   ├── config/
│   │   └── settings.py     ← Pydantic settings (type-safe, cached)
│   ├── api/
│   │   └── main.py         ← FastAPI entrypoint
│   └── utils/
│       └── logging.py      ← OTel-aware JSON logger
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── infra/                  ← Terraform / Bicep / OTel / Grafana configs
└── .github/workflows/      ← CI/CD (lint + unit + integration + docker build)
```

---

## 🛠️ Prerequisites (All Templates)

| Tool | Install |
|---|---|
| `uv` (Python package manager) | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Docker + Docker Compose v2 | [docs.docker.com](https://docs.docker.com/get-docker/) |
| NVIDIA Container Toolkit | [nvidia.com/toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) _(GPU templates only)_ |
| Git | Pre-installed on most systems |

---

## 🏛️ Design Principles

- **Security First**: Secrets only via `.env` (never hardcoded). All inputs validated.
- **Configurability**: Every meaningful behaviour is controlled by `config.yaml` — no code changes needed.
- **Modularity**: Clean/Hexagonal architecture — agents, tools, config, API are fully decoupled.
- **Observability**: OTel instrumentation from day 1 — trace IDs in every log line.
- **Testability**: Unit tests mock all external services; integration tests use Docker Compose services.

---

## 📜 License
This monorepo and its CLI tool are MIT-licensed.
Individual template blueprints are **Proprietary** — intended for client delivery as private repositories.
