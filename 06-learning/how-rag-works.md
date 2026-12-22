# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation ([RAG](/06-learning/how-rag-works)) solves a fundamental [LLM](/06-learning/how-rag-works) limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

In this homelab, the RAG system serves as a **knowledge sidecar** running on `orin-nano`. It indexes three document sources — `homelab-iac`, `lab-runner`, and `OtterWiki` — into a Qdrant vector database, then exposes a search API that the Raphael agent queries before answering questions.

### High-Level Data Flow

```
Documents (repos + wiki)
        │
        ▼
  sync_rag.py ──► chunk & hash ──► POST /index
        │                              │
        │                        server.py (FastAPI)
        │                              │
        │                     chunk_markdown()
        │                              │
        │                     FastEmbed (BAAI/bge-small-en-v1.5)
        │                              │
        │                     Qdrant (localhost:6333)
        │
  User Query ──► POST /search ──► cosine similarity
        │                              │
        ▼                              ▼
  Top-K chunks injected into LLM prompt
```

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere.

---

## 2. Configuration & Components

### Document Sources & Filtering

`sync_rag.py` collects documents from three origins:

| Source | Location | Method |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | Local `rglob` scan |
| `lab-runner` | `~/lab-runner` | Local `rglob` scan |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded.

### Incremental Sync via SHA-256 Hashing

Each document's text is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each run:

1. **New or changed files** (hash differs from cache) → queued for indexing.
2. **Deleted files** (key in previous cache but absent now) → explicitly removed from Qdrant via `_delete_doc_points`.
3. **Unchanged files** → skipped entirely, saving embedding compute.

A `--reset` flag wipes the entire collection and re-indexes everything from scratch.

### Chunking Strategy (`chunk_markdown`)

The server-side `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap:

- Splits on double-newline boundaries (paragraph breaks).
- Merges short blocks (<90 chars) and heading blocks with the next block to preserve context.
- Large blocks that exceed chunk size are split with a sliding window (`size - overlap` step).

Each chunk is prefixed with `[source/path]` before embedding, giving the model provenance context.

### Embedding Model & Vector Store

| Component | Detail |
|---|---|
| Model | `BAAI/bge-small-en-v1.5` via FastEmbed |
| Vector dim | 384 |
| Distance | Cosine similarity |
| Collection | `homelab_knowledge` |
| Cache path | `/opt/raphael-rag/cache` |

The BGE model uses a query prefix (`"Represent this sentence for searching relevant passages: "`) at search time to improve retrieval quality — a standard practice for the BGE family.

### Point Structure

Each indexed chunk becomes a Qdrant `PointStruct` with:

- **ID**: MD5 of `source:path:chunk_index` (deterministic, dedup-safe).
- **Vector**: 384-dim embedding.
- **Payload**: `source`, `path`, `chunk` (index), `hash` (normalized SHA-256), `text` (raw chunk content).

---

## 3. Deployment & Wiring

### Server Endpoints

`server.py` exposes a FastAPI app on `orin-nano`:

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search, top-K |

The server connects to Qdrant at `http://localhost:6333` — both run on the same Orin Nano device.

### Client Configuration

`sync_rag.py` reads its target from `config.py`:

- **`RAG_URL`** — base URL of the FastAPI server (e.g., `http://orin-nano:8080`).
- **`WIKI_HOST`** — hostname/IP of the OtterWiki instance for SSH-based doc collection.

The `_rag_node_label()` helper resolves the RAG node's human-readable name by cross-referencing `lab-runner/inventory.json`.

### Integration with Raphael Agent

The `capability_gate.py` module lists `rag_search` as a **core grounding tool** — it's always included in the matched tool set regardless of prompt content. This means every Raphael interaction has RAG search available, ensuring answers are grounded in actual homelab documentation rather than hallucinated.

### Typical Workflow

1. **Edit docs** in `homelab-iac`, `lab-runner`, or OtterWiki.
2. **Run `sync_rag.py`** (manually or via playbook) — only changed files are re-indexed.
3. **Query via `/search`** — Raphael calls `rag_search`, gets top-K chunks, injects them into the LLM prompt.
4. **LLM answers** with grounded, current context from your actual infrastructure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM a question, so the answer is grounded in real data. |
| **LLM** | Large Language Model — the AI model (like GPT or Llama) that generates text responses. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code, used for understanding code relationships beyond plain text. |
| **SHA-256** | A cryptographic hash function that produces a unique fingerprint for any file; used here to detect changes. |
| **MD5** | A (weaker) hash function used here only for generating deterministic point IDs, not for security. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without needing a GPU-heavy framework. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` is the small English variant used here. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Cosine Similarity** | A measure (0 to 1) of how similar two vectors are by comparing their angle; higher = more relevant. |
| **FastAPI** | A modern Python web framework used to expose the

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:52 PM EST.*
