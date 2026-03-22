# 🎨 Multimodal RAG

> **Golden Stack #6** — Rich Document Intelligence: PDFs, Images, Audio, Scanned Documents

This blueprint builds a **multimodal RAG pipeline** capable of ingesting and querying complex, unstructured data: scanned PDFs, architectural plans, medical reports, diagrams, and audio transcripts. The frontend includes an interactive document viewer with OCR bounding box overlay and annotation canvas.

---

## 🏗️ Architecture

```
  User uploads document (PDF/Image/Audio)
              │
              ▼
┌─────────────────────────────────────────────────────────┐
│  INGESTION PIPELINE                                      │
│                                                          │
│  ┌──────────────────┐  ┌──────────────────────────────┐ │
│  │ Unstructured.io  │  │ Azure AI Document Intelligence│ │
│  │ (OCR + chunking) │  │ (forms, tables, invoices)    │ │
│  └────────┬─────────┘  └───────────────┬──────────────┘ │
│           │                            │                  │
│           ▼  DLP Filter (Presidio)     ▼                  │
│  ┌──────────────────────────────────────────────────────┐│
│  │         Elasticsearch 8.x (hybrid index)             ││
│  │  • Dense vectors (text-embedding-3-large)             ││
│  │  • Sparse vectors (ELSER v2)                          ││
│  │  • BM25 keyword                                       ││
│  │  • Bounding box metadata per chunk                    ││
│  └──────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
              │
              ▼  Query time
┌─────────────────────────────────────────────────────────┐
│  Vision LLM (GPT-4o / Llama-3.2-Vision / Qwen2-VL)     │
│  • Answers questions considering image context           │
│  • References specific pages and regions                 │
└─────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────┐
│  Next.js Document Viewer                                  │
│  • PDF.js inline rendering                               │
│  • OCR bounding box overlay                              │
│  • Interactive annotation canvas                         │
│  • Inline Q&A chat panel                                 │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- Docker + Docker Compose v2.x
- NVIDIA GPU (optional — for local vision models; use GPT-4o otherwise)
- `uv` package manager

### 1. Configure
```bash
cp .env.example .env
cp config.yaml.example config.yaml
nano .env   # Set OPENAI_API_KEY, ELASTICSEARCH_PASSWORD, storage credentials
```

### 2. Start Infrastructure
```bash
make up-infra    # Elasticsearch, Kibana, Presidio DLP, OTel Collector, Postgres
```

### 3. Initialise Elasticsearch
```bash
make es-init     # Creates the multimodal index + loads ELSER model
```

### 4. Ingest Your First Documents
```bash
# Place documents in ./data/documents/
make ingest
```

### 5. Run App
```bash
make up      # Start full stack including API and frontend
# API: http://localhost:8080
# Kibana: http://localhost:5601
```

---

## ⚙️ Key Configuration

### OCR Provider Selection (`config.yaml`)
```yaml
ingestion:
  primary_provider: unstructured     # unstructured | local
  unstructured:
    ocr:
      languages: spa,eng             # ISO 639-2 codes
      extract_bounding_boxes: true   # Required for frontend overlay

  azure_doc_intelligence:
    enabled: true
    prefer_for:
      - forms_and_tables             # Better than Unstructured for forms
      - receipts_and_invoices
```

### Hybrid Search Weights (`config.yaml`)
```yaml
vector_db:
  search:
    hybrid_weights:
      bm25: 0.3           # Keyword exact match
      knn_dense: 0.5      # Semantic similarity
      elser_sparse: 0.2   # Learned sparse retrieval (ELSER)
```

### DLP on OCR Outputs (`config.yaml`)
```yaml
security:
  dlp:
    enabled: true
    apply_at:
      - ocr_output        # Strip PII before indexing
      - api_response      # Strip PII before returning to user
```

---

## 🛡️ Data Loss Prevention (DLP)

PII is redacted **at the OCR stage** — before any text is stored in Elasticsearch:
- `PERSON` names → replaced with `[REDACTED]`
- `EMAIL_ADDRESS` → masked as `***@***.***`
- `PHONE_NUMBER` → masked
- Configurable via `config.yaml` `security.dlp.presidio.entities`

---

## 📦 Supported File Types

| Format | OCR Engine | Notes |
|---|---|---|
| PDF (text) | Unstructured | Native text extraction |
| PDF (scanned) | Unstructured + Tesseract | Full OCR |
| DOCX / PPTX / XLSX | Unstructured | Native parsing |
| PNG / JPG / TIFF | Unstructured + Vision LLM | Image understanding |
| Audio (MP3/WAV) | Whisper (via Unstructured) | Transcript generation |

---

## 🧪 Testing

```bash
make test-unit      # Unit tests (no Elasticsearch needed)
make test           # Full suite (requires running stack)
make ingest         # Test ingestion with sample documents
```

---

## 📄 License
Proprietary — All rights reserved.
