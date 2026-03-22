# ☁️ Azure Enterprise

> **Golden Stack #3** — ENS Alto / Microsoft Ecosystem / Maximum Compliance

The enterprise standard for large organisations operating on **Microsoft Azure**. Designed for maximum compliance (ENS Alto, SOC2, ISO 27001) while using the full power of the Azure AI portfolio.

---

## 🏗️ Architecture

```
  Browser / Teams
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Next.js + AG-UI Protocol                                 │
│  (Microsoft Agentic UI — CopilotKit-backed)               │
└─────────────────┬────────────────────────────────────────┘
                  │  REST + WebSocket (AG-UI)
                  ▼
┌──────────────────────────────────────────────────────────┐
│  FastAPI + LangGraph (Stateful Agent Orchestration)       │
│                                                           │
│  ┌──────────────┐  ┌─────────────────┐                   │
│  │ Azure Content│  │ Azure Functions  │                   │
│  │ Safety       │  │ (tool bridge)    │                   │
│  └──────────────┘  └─────────────────┘                   │
└──────────────────────────────────────────────────────────┘
        │ Semantic search          │ Inference
        ▼                          ▼
┌──────────────────┐   ┌──────────────────────────────┐
│  Azure AI Search │   │  Azure AI Foundry             │
│  • Hybrid search │   │  • GPT-4o, o3-mini, Phi-4    │
│  • Semantic rank │   │  • Serverless or Dedicated    │
│  • ELER v2       │   │  • Prompt Flow tracing        │
└──────────────────┘   └──────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│  Azure Monitor + Application Insights + OTel             │
│  Microsoft Purview (Data Governance)                     │
└──────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- Azure subscription with Contributor access
- Azure CLI: `az login`
- Terraform (for infra provisioning): or use the Bicep templates
- `uv` package manager

### 1. Provision Azure Infrastructure
```bash
cp .env.example .env
nano .env                # Fill Azure subscription/tenant IDs at minimum
make infra-plan          # Review what will be created
make infra-deploy        # Create: AI Foundry, AI Search, Storage, Postgres, etc.
```

### 2. Configure Application
```bash
# The infra deploy outputs all endpoints — copy them to .env
cp config.yaml.example config.yaml
make install
make dev
```

---

## ⚙️ Key Configuration

### Switching Model Endpoint Type (`config.yaml`)
```yaml
inference:
  endpoint_type: serverless     # serverless | dedicated | vllm_aca

  azure_ai_foundry:
    model: gpt-4o              # gpt-4o | o3-mini | phi-4 | llama-3.3-70b
```

### Hybrid Search Tuning
```yaml
vector_db:
  search:
    hybrid_enabled: true
    semantic_ranker: true
    top_k: 10
```

### Content Safety Thresholds
```yaml
security:
  content_safety:
    severity_threshold: 2     # 0-6; blocks content at or above this level
    categories:
      - Hate
      - Violence
      - SelfHarm
      - Sexual
```

---

## 🛡️ Compliance Matrix

| Control | Implementation |
|---|---|
| ENS Alto | Azure Private Link + Content Safety + Purview |
| SOC2 | Audit logging + App Insights + Managed Identity auth |
| GDPR | EU Azure regions + Soft-delete + Data residency config |
| ISO 27001 | Role-based access (RBAC) + Key Vault + TLS everywhere |

---

## 🔑 Azure Services Provisioned (via Terraform)

- Azure AI Foundry Hub + Project
- Azure AI Search (Standard tier)
- Azure OpenAI (for embeddings)
- Azure Container Apps (optional vLLM)
- Azure PostgreSQL Flexible Server
- Azure Storage Account (with soft-delete + versioning)
- Azure AI Content Safety
- Azure Key Vault
- Application Insights + Log Analytics Workspace

---

## 🧪 Testing

```bash
make test-unit         # Unit tests (no Azure required)
make test-azure        # Integration tests against real Azure services
```

---

## 📄 License
Proprietary — All rights reserved.
