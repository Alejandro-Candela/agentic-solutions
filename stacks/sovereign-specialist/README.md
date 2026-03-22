# 🔒 Sovereign Specialist

> **Golden Stack #1** — 100% On-Premises, Air-Gapped, Sovereign AI Agent

This blueprint is for organisations requiring **absolute data sovereignty**: all inference, orchestration, vector storage, and observability happens inside your perimeter. No data ever leaves the building.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                  SOVEREIGN PERIMETER                 │
│                                                       │
│  ┌──────────┐   ┌──────────────┐   ┌─────────────┐  │
│  │  Next.js │──▶│  FastAPI     │──▶│  LangGraph  │  │
│  │ Fluent UI│   │  (port 8080) │   │  Supervisor │  │
│  └──────────┘   └──────────────┘   └─────┬───────┘  │
│                         │                 │           │
│            ┌────────────┴──┐    ┌─────────▼────────┐ │
│            │  Presidio DLP │    │   vLLM / NIM     │ │
│            │  (PII filter) │    │  (GPU inference) │ │
│            └───────────────┘    └──────────────────┘ │
│                                                       │
│  ┌──────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │  Qdrant  │  │     n8n      │  │  OTel+Grafana  │  │
│  │(vector DB│  │(self-hosted) │  │  Prometheus    │  │
│  └──────────┘  └──────────────┘  └────────────────┘  │
└─────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- Docker + Docker Compose v2.x
- NVIDIA Container Toolkit (for GPU inference)
- `uv` package manager: `curl -LsSf https://astral.sh/uv/install.sh | sh`

### 1. Configure
```bash
cp .env.example .env
cp config.yaml.example config.yaml
# Edit .env with your values (fill all <CHANGE_ME> placeholders)
nano .env
```

### 2. Start Infrastructure
```bash
make up-infra     # Postgres, Qdrant, n8n, Presidio, OTel, Grafana
```

### 3. Pull and Start Inference
```bash
# Option A: vLLM (requires NVIDIA GPU)
docker compose up -d vllm

# Option B: NVIDIA NIM
# Set INFERENCE_PROVIDER=nvidia-nim in .env, then:
docker compose up -d  # NIM container auto-starts
```

### 4. Run the Application
```bash
make install   # Install Python deps with uv
make dev       # Start FastAPI with hot-reload
```

---

## ⚙️ Configuration

All behaviour is controlled by two files:

| File | Purpose |
|---|---|
| `.env` | Secrets, credentials, URLs |
| `config.yaml` | App behaviour, agent topology, security policies |

### Key Config Sections (`config.yaml`)

```yaml
inference:
  provider: vllm         # vllm | nvidia-nim
  vllm:
    model: meta-llama/Llama-3.3-70B-Instruct
    tensor_parallel_size: 1    # Increase for multi-GPU

agents:
  - id: supervisor
    role: "Supervisor Agent"
  - id: retriever
    role: "RAG Retrieval Agent"

security:
  pii_redaction:
    enabled: true
    apply_to: both          # inputs AND outputs
  mtls:
    enabled: true            # Nginx mTLS

observability:
  otel:
    trace_sample_rate: 1.0
```

### Key `.env` Variables

| Variable | Description |
|---|---|
| `INFERENCE_PROVIDER` | `vllm` or `nvidia-nim` |
| `VLLM_MODEL` | Model identifier (HuggingFace format) |
| `PRESIDIO_PII_REDACTION_ENABLED` | Enable/disable PII redaction |
| `NGINX_MTLS_ENABLED` | Enable mTLS on Nginx reverse proxy |
| `COMPLIANCE_STANDARD` | `GDPR` / `ENS-Alto` / `ISO27001` / `HIPAA` |

---

## 🛡️ Security Controls

- **Microsoft Presidio**: Redacts PII (PERSON, EMAIL, PHONE, IBAN, NIF) from inputs **and** outputs before any response is returned
- **Nginx mTLS**: Mutual TLS authentication — only clients with valid certificates can connect
- **Air-gapped network**: The Docker `sovereign-net` bridge network has `internal: true` option available — set in `docker-compose.yml` for fully isolated deployments
- **JWT authentication**: HS256-signed tokens for API access

---

## 📊 Observability Stack

| Tool | URL | Purpose |
|---|---|---|
| Grafana | `http://localhost:3000` | Dashboards |
| Prometheus | `http://localhost:9090` | Metrics |
| Grafana Tempo | `http://localhost:3200` | Distributed traces |
| n8n | `http://localhost:5678` | Workflow automation |
| Qdrant | `http://localhost:6333/dashboard` | Vector DB UI |

---

## 🧪 Testing

```bash
make test           # Full test suite with coverage
make test-unit      # Unit tests only (no external services needed)
make test-integration  # Requires running Docker stack
```

---

## 📁 Project Structure

```
sovereign-specialist/
├── .env.example          ← Copy to .env and fill values
├── config.yaml.example   ← Copy to config.yaml
├── docker-compose.yml    ← Full local stack
├── Makefile              ← Dev shortcuts
├── pyproject.toml        ← uv-managed dependencies
├── src/
│   ├── agents/           ← LangGraph agent definitions
│   ├── tools/            ← Agent tools (search, summarize, etc.)
│   ├── config/
│   │   └── settings.py   ← Pydantic settings loader
│   ├── api/
│   │   └── main.py       ← FastAPI application
│   └── utils/
│       └── logging.py    ← OTel-aware structured logger
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
├── infra/
│   ├── otel/             ← OTel Collector config
│   ├── grafana/          ← Grafana provisioning
│   ├── prometheus/       ← Prometheus config
│   └── sql/              ← DB init scripts
└── prompts/              ← Agent system prompt files
```

---

## 🏛️ Compliance

This stack is designed for:
- **GDPR** — All data processing on-premises, no third-party data sharing
- **ENS Alto** — Spanish National Security Scheme high-level compliance
- **HIPAA** — Healthcare data protection (enable audit logging + mTLS)
- **ISO 27001** — Information security management

---

## 📄 License
Proprietary — All rights reserved by the template author.
