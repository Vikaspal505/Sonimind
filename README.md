# Sonimind — Voice-Native Multilingual RAG

> **Sonimind** is a voice-first, multilingual Retrieval-Augmented Generation (RAG) system that answers questions in **English, हिंदी (Hindi), and Hinglish** with grounded evidence and intelligent refusal.

---

## ✨ What It Does

Sonimind lets you ask questions by voice or text — in any of three languages — and receives grounded, evidence-backed answers from an indexed corpus. If there is no supporting evidence, it **honestly refuses** rather than hallucinating.

| Capability | Description |
|---|---|
| 🎤 Voice Input | Browser-native Web Speech API (no external STT key needed) |
| 🌐 Multilingual | English · हिंदी · Hinglish — auto-detected |
| 🔍 Hybrid Retrieval | Dense (semantic) + BM25 (sparse) with adaptive α weighting |
| 🧠 Query Analysis | Language, type, complexity, and strategy auto-selection |
| ⚖️ Evidence Intelligence | Deduplication, diversity scoring, coherence, grounding decision |
| 🛡️ Honest Refusal | No hallucinations — refuses when evidence is insufficient |
| ⚡ Judge Mode | Live pipeline trace + real P50/P70/P100 latency analytics |

---

## 📁 Project Structure

```
sonimind-rag-ai-main/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app factory
│   │   ├── config.py            # Settings via environment variables
│   │   ├── exceptions.py        # Exception handlers
│   │   ├── logging_config.py    # Structured logging setup
│   │   └── api/routes/
│   │       ├── health.py        # GET /health — smoke test
│   │       ├── query.py         # POST /api/v1/query — full RAG pipeline
│   │       └── stt.py           # POST /api/v1/stt — optional server-side STT
│   └── modules/
│       ├── query_analyzer.py    # Language + query type detection
│       ├── evidence.py          # Evidence Intelligence module
│       ├── sparse_retrieval.py  # BM25 sparse retriever
│       ├── data_pipeline.py     # Data loading and chunking
│       ├── official_corpus.py   # MSMARCO-XI official corpus loader
│       ├── sample_seeder.py     # Demo corpus seeder
│       ├── telemetry.py         # Latency aggregator & Judge Mode
│       ├── embeddings/          # HashingEmbeddingProvider (dependency-free)
│       ├── generation/          # GroundedGenerator (deterministic + LLM)
│       ├── retrieval/           # OrchestratedHybridRetriever
│       ├── reranking/           # FlashRank reranker (with fallback)
│       └── chunking/            # Text chunking strategies
├── frontend/
│   └── static/
│       ├── index.html           # Single-page app
│       ├── style.css            # Dark glassmorphic UI
│       └── app.js               # Voice + query controller
├── data/
│   ├── samples/                 # Demo corpus (demo_docs.json)
│   └── official/                # MSMARCO-XI official data (optional)
├── tests/                       # Pytest test suite
├── .env.example                 # Environment variable template
├── requirements.txt             # Production dependencies
└── Dockerfile                   # Container image definition
```

---

## 🚀 Quick Start (Local)

### Prerequisites

- **Python 3.10+** (tested on 3.14)
- No API keys required for the default demo run

### 1. Clone and enter the project

```bash
git clone <your-repo-url>
cd sonimind-rag-ai-main
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment (optional)

```bash
# Windows
copy .env.example .env

# Linux / macOS
cp .env.example .env

# Edit .env to add optional API keys (Gemini, OpenAI, Sarvam)
```

### 4. Run the server

```bash
# Run from the backend/ directory
cd backend
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### 5. Open in browser

```
http://localhost:8000
```

The frontend is served automatically from `frontend/static/` — no separate frontend server needed.

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Service health check |
| `POST` | `/api/v1/query` | Full RAG pipeline query |
| `GET` | `/api/v1/judge` | Pipeline analytics (Judge Mode) |
| `POST` | `/api/v1/stt` | Optional server-side STT (requires `SARVAM_API_KEY`) |

### Example: Health Check

```bash
curl http://localhost:8000/health
# {"status":"ok","service":"Sonimind","version":"0.1.0","timestamp":"..."}
```

### Example: Query

```bash
curl -X POST http://localhost:8000/api/v1/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is Retrieval-Augmented Generation?"}'
```

**Response:**
```json
{
  "query": "What is Retrieval-Augmented Generation?",
  "answer": "Based on retrieved evidence (Retrieval-Augmented Generation — Core Concepts): \"Retrieval-Augmented Generation (RAG) is an AI architecture that combines a retrieval system with a language model.\"",
  "refused": false,
  "refusal_reason": null,
  "sources": [
    {
      "chunk_id": "doc_rag_en_01_c1",
      "text": "Retrieval-Augmented Generation (RAG) is an AI architecture...",
      "score": 1.0,
      "method": "hybrid",
      "metadata": { "language": "en", "corpus": "demo" }
    }
  ],
  "telemetry": {
    "total_latency_ms": 16.11,
    "alpha_used": 0.7,
    "alpha_source": "adaptive",
    "grounding_status": "grounded",
    "detected_language": "en"
  }
}
```

---

## ⚙️ RAG Pipeline

Each query goes through 5 stages:

```
User Query (voice or text)
       │
       ▼
┌─────────────────────────┐
│  1. Query Analysis      │  Language · Type · Complexity · Keywords
└──────────┬──────────────┘
           │  adaptive α, top_k
           ▼
┌─────────────────────────┐
│  2. Hybrid Retrieval    │  Dense (embedding) + BM25 (sparse)
└──────────┬──────────────┘
           │  ranked candidates
           ▼
┌─────────────────────────┐
│  3. Reranking           │  FlashRank cross-encoder (fallback: score sort)
└──────────┬──────────────┘
           │  reranked candidates
           ▼
┌─────────────────────────┐
│  4. Evidence Intel      │  Dedup · Diversity · Coherence · Grounding decision
└──────────┬──────────────┘
           │  evidence bundle
           ▼
┌─────────────────────────┐
│  5. Generation          │  Evidence-grounded answer OR honest refusal
└──────────┬──────────────┘
           │
           ▼
    Response + Telemetry
```

### Adaptive α (Hybrid Weight)

The Query Analyzer automatically selects the optimal retrieval balance:

| Query Type | α | Strategy |
|---|---|---|
| Factual | 0.70 | Dense-weighted (semantic similarity preferred) |
| Keyword | 0.30 | Sparse-weighted (BM25 preferred) |
| Conversational | 0.50 | Balanced |
| Mixed | 0.60 | Slightly dense |

You can override α manually via the UI slider or the `alpha` field in the API request.

---

## 🔧 Environment Variables

Copy `.env.example` to `.env` and configure as needed:

```env
# Core
APP_NAME=Sonimind
APP_ENV=development
DEBUG=false
LOG_LEVEL=INFO
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000

# Optional: LLM for richer generation
# (deterministic evidence-quoting fallback if not set)
# GEMINI_API_KEY=your_key_here    ← tried first
# OPENAI_API_KEY=your_key_here    ← tried second

# Optional: Server-side STT via Sarvam AI
# (browser Web Speech API is the primary voice path; no key needed)
# SARVAM_API_KEY=your_key_here
# SARVAM_STT_MODEL=saarika:v2

# Corpus selection: "demo" (default) or "official" (MSMARCO-XI)
# SONIMIND_CORPUS=demo

# Data paths (relative to project root)
DATA_RAW_DIR=data/raw
DATA_PROCESSED_DIR=data/processed
DATA_SAMPLES_DIR=data/samples
```

> **Note:** All API keys are optional. The app runs fully offline using its dependency-free deterministic generation path and the browser's built-in Web Speech API.

---

## 📊 Corpus Modes

Sonimind supports two corpus modes controlled by `SONIMIND_CORPUS`:

### `demo` (default)
- Uses `data/samples/demo_docs.json`
- Pre-loaded with RAG concepts in English, Hindi, and Hinglish
- Works immediately with zero setup
- Clearly labelled as demo data in every response

### `official` (MSMARCO-XI)
- Uses validated `ai4bharat/MSMARCO-XI` multilingual dataset
- Requires building the data artifact under `data/official/`
- Set `SONIMIND_CORPUS=official`
- **Fails loudly** if the artifact is missing — never silently falls back to demo data while claiming MSMARCO-XI

---

## 🎤 Voice Features

Sonimind uses the **browser's built-in Web Speech API** — no external API key required:

1. Click the 🎤 microphone orb or the mic icon in the text composer
2. Speak your question in English, हिंदी, or Hinglish
3. The transcript appears in the input field automatically
4. Submit to the full RAG pipeline

**Language Selection:** Use the segmented control (English / हिंदी / Hinglish) to set the recognition locale. Hinglish uses `en-IN` (Roman-script mixed-language queries).

> **Note:** Voice recognition requires a Chromium-based browser (Chrome, Edge). The text input works in all modern browsers.

---

## 🔍 Judge Mode

Toggle **Judge Mode** (enabled by default) to expose the full pipeline trace:

- **Live Pipeline** — step-by-step execution status with real timestamps  
- **Performance** — latest request latency, P50/P70/P100 percentiles across all session runs  
- **Technical Proof** — query analysis output, evidence intelligence decisions, detected language, alpha source, keyword extraction

> Judge Mode uses only **real** measured values from the live API. No values are fabricated or hard-coded.

---

## 🐳 Docker Deployment

```bash
# Build the image
docker build -t sonimind .

# Run the container
docker run -p 8000:8000 --env-file .env sonimind
```

Access the app at `http://localhost:8000`.

---

## 🧪 Running Tests

```bash
# From the project root
pip install -r backend/requirements-dev.txt
pytest
```

Test configuration is in `pytest.ini`.

---

## 📦 Production Dependencies

All lightweight and serverless-safe (no GPU, no large model downloads):

| Package | Version | Purpose |
|---|---|---|
| `fastapi` | ≥0.115.0 | Web framework |
| `uvicorn[standard]` | ≥0.32.0 | ASGI server |
| `pydantic-settings` | ≥2.6.0 | Config via env vars |
| `python-dotenv` | ≥1.0.0 | `.env` file loading |
| `httpx` | ≥0.27.0 | Async HTTP client (Sarvam STT) |
| `python-multipart` | ≥0.0.9 | File upload support |

> Heavy ML dependencies (transformers, torch, etc.) are **optional** and only imported when explicitly configured. The default path is fully dependency-free.

---

## 🏗️ Architecture Notes

### No external dependencies by default
Sonimind runs anywhere — laptop with no internet, serverless function, constrained CI — without GPU, large model downloads, or cloud keys.

### Consistent embedding space
`HashingEmbeddingProvider` is used for both document ingestion and query encoding, ensuring both live in the same vector space. Using different providers would collapse queries to a mismatched dimension, breaking dense retrieval.

### Honest refusal over hallucination
Sonimind's Evidence Intelligence module scores grounding, diversity, and coherence for each candidate set. When evidence is insufficient, it refuses rather than generating a plausible-but-ungrounded answer.

### Static frontend served by FastAPI
`frontend/static/` is mounted at the root (`/`) by FastAPI's `StaticFiles`. This means a single `uvicorn` process serves both the REST API and the frontend — no reverse proxy needed for local development.

---

## 📝 License

Created for the **HH Goa 2026 AI Challenge — Task 2** (Voice-native multilingual RAG).

---

## 🙏 Acknowledgements

- [FastAPI](https://fastapi.tiangolo.com/) — modern async Python web framework  
- [ai4bharat/MSMARCO-XI](https://huggingface.co/datasets/ai4bharat/MSMARCO-XI) — multilingual QA retrieval dataset  
- [Sarvam AI](https://www.sarvam.ai/) — Indian language speech-to-text (optional integration)  
- [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) — browser-native voice recognition  
