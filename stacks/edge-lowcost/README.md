# ⚡ Edge & Low-Cost

> **Golden Stack #5** — Zero API Cost, Local Models, SMB-Ready

This blueprint targets **SMBs, startups, and internal productivity tools** where recurring API costs are unacceptable. All inference runs locally via Ollama — no OpenAI bill, no data leaving your network.

**Monthly infrastructure cost: ~$0** (beyond self-hosted hardware or a modest VPS).

---

## 🏗️ Architecture

```
  User (Chat UI / API)
         │
         ▼
┌────────────────────────────────────────┐
│  Chainlit UI (or Next.js)              │
│  • Streaming responses                 │
│  • File upload (multi-modal)           │
└────────────┬───────────────────────────┘
             │
             ▼
┌────────────────────────────────────────┐
│  n8n AI Agent (Native AI nodes)        │
│  • AI Agent node                       │
│  • Chat Memory Manager                 │
│  • Embeddings Ollama                   │
│  • Vector Store Retriever (pgvector)   │
└────────────┬───────────────────────────┘
             │
    ┌────────┴──────────┐
    │                   │
    ▼                   ▼
┌──────────┐   ┌─────────────────────┐
│  Ollama  │   │  PostgreSQL          │
│  Local   │   │  + pgvector          │
│  LLM     │   │  (vector DB + meta) │
│ (8B–14B) │   └─────────────────────┘
└──────────┘
             │
             ▼
┌────────────────────────────────────────┐
│  Langfuse (self-hosted)                │
│  • Cost tracking per request           │
│  • Trace all LLM calls                 │
└────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- Docker + Docker Compose v2.x
- 8GB+ RAM (16GB recommended for 8B models)
- `uv` package manager

### 1. Configure
```bash
cp .env.example .env
cp config.yaml.example config.yaml
nano .env   # Set POSTGRES_PASSWORD, CHAINLIT_AUTH_SECRET, n8n passwords
```

### 2. Start Stack
```bash
make up       # Start Ollama, PostgreSQL, n8n, Langfuse
```

### 3. Pull Local Model
```bash
make pull-model   # Pulls OLLAMA_MODEL from .env (default: llama3.1:8b)
# Or manually: docker compose exec ollama ollama pull mistral-small
```

### 4. Run App
```bash
make dev      # Chainlit UI on http://localhost:8080
```

---

## ⚙️ Key Configuration

### Choosing a Model (`config.yaml` + `.env`)

| Model | VRAM | Speed | Quality | Use Case |
|---|---|---|---|---|
| `llama3.1:8b` | ~6GB | Fast | Good | Chat, Q&A |
| `llama3.1:8b-q4_K_M` | ~4.7GB | Very fast | Slightly lower | Resource-constrained |
| `mistral-small:latest` | ~14GB | Medium | Very good | Complex reasoning |
| `gemma2:9b` | ~6GB | Fast | Good | Multilingual |

### pgvector HNSW Index Tuning
```yaml
vector_db:
  pgvector:
    index_type: hnsw
    hnsw:
      m: 16                    # Higher = better recall, more memory
      ef_construction: 64      # Higher = better index quality, slower build
      ef_search: 40            # Higher = better recall, slower queries
```

---

## 💰 Cost Breakdown

| Component | Cost |
|---|---|
| Ollama inference | $0 (local) |
| PostgreSQL + pgvector | $0 (local Docker) |
| n8n (self-hosted) | $0 |
| Langfuse (self-hosted) | $0 |
| **Total recurring** | **$0/month** |
| Hardware (VPS 16GB RAM, 4 vCPU) | ~$30–60/month |

---

## 🧪 Testing

```bash
make test-unit
# Integration tests require the Docker stack running
make test
```

---

## 📄 License
Proprietary — All rights reserved.
