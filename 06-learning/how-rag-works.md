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

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere on the network.

## 2. Configuration & Components

### Document Sources & Collection

| Source | Location | File Types |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH → `/opt/otterwiki/app-data/repository` | `.md` only |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. The file `inventory.json` and `static/sw.js` are also excluded.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5`, producing **384-dimensional** vectors. Cache is stored at `/opt/raphael-rag/cache`. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time to align with BGE's asymmetric retrieval design.

### Chunking Strategy (`chunk_markdown`)

Documents are split into chunks of **900 characters** with **140-character overlap**. The algorithm:

1. Split on double-newline boundaries into blocks.
2. Merge short blocks (<90 chars) or heading-only blocks into the next block.
3. Accumulate blocks up to 900 chars; oversized blocks are split with the overlap step.

Each chunk is embedded with its source path prepended: `[source/path]\n{chunk_text}`.

### Vector Store (Qdrant)

| Setting | Value |
|---|---|
| Collection | `homelab_knowledge` |
| Distance | Cosine |
| Vector size | 384 |
| Point ID | MD5 of `source:path:chunk_index` |
| Payload fields | `source`, `path`, `chunk`, `hash`, `text` |

### Incremental Sync (`sync_rag.py`)

A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks per-document digests. On each run:

- **New/changed files** → sent to `POST /index`.
- **Deleted files** → removed via Qdrant filter-delete on `source` + `path`.
- **Unchanged files** → skipped entirely.

A `--reset` flag wipes the collection and re-indexes everything.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset) |
| `/search` | POST | Cosine similarity search |

Qdrant listens on `localhost:6333` on `orin-nano`. The FastAPI server (`server.py`) binds to the same host and is reachable via the `RAG_URL` config variable.

### Server Setup

The server runs as a FastAPI app initialized on `orin-nano`. Key environment setup:

```python
os.environ["FASTEMBED_CACHE_PATH"] = "/opt/raphael-rag/cache"
```

The collection is auto-created on startup via `ensure_collection()` if it doesn't already exist.

### Client Wiring

`sync_rag.py` imports `RAG_URL` and `WIKI_HOST` from `config.py`. It resolves the node label by cross-referencing `lab-runner/inventory.json` for hostname-to-IP mapping. Wiki documents are fetched over SSH using `run_ssh()` with a 12-second timeout.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple, meaning it's **always available** to the agent regardless of prompt content. This ensures every conversation can be grounded against the indexed knowledge base without explicit tool invocation.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` provisions the Qdrant dependencies (`qdrant-client`, `fastembed`, `PointStruct`, `VectorParams`) on `orin-nano`, establishing the runtime environment for the RAG sidecar.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM, so answers are grounded in real data rather than just training weights. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Llama) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure, used for semantic chunking of code files. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without needing a GPU or external API. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Cosine Similarity** | A measure of how similar two vectors are (0–1 scale), used here to rank search results by relevance. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **Sidecar** | A supporting service running alongside the main application (here, `server.py` runs beside the Raphael agent). |
| **Upsert** | A database operation that inserts a new record or updates an existing one — used when re-indexing changed documents. |
| **Top-K** | The number of most-relevant results returned from a search (default: 5 in this system). |
| **Overlap** | When chunking, repeating a small portion of the previous chunk at the start of the next to preserve context across boundaries. |
| **SHA-256** | A cryptographic hash function used here to detect file changes by comparing content digests. |
| **BGE** | BAAI General Embedding — the family of models (`bge-small-en-v1.5`) used for text-to-vector conversion. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:46 AM EST.*
