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

## 2. Configuration & Components

### Document Sources & Collection

| Source | Location | File Types |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH → `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped. All collected text passes through `redact_text()` before indexing.

### Embedding Model

The server uses **FastEmbed** with model `BAAI/bge-small-en-v1.5`, producing 384-dimensional vectors. The model cache lives at `/opt/raphael-rag/cache`. For search queries, a prefix is prepended:

> `"Represent this sentence for searching relevant passages: "`

This is the BGE-recommended query prefix that improves retrieval quality.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses a paragraph-aware approach:

1. Split on double-newline boundaries
2. Merge short blocks (<90 chars) and headings with the next block
3. Pack blocks into chunks up to 900 chars
4. Oversized blocks are split with sliding-window overlap

Each chunk is embedded with its source metadata prepended: `"[source/path]\n{chunk_text}"`.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` and uses **cosine distance**. Each point stores:

- **id**: MD5 of `source:path:chunk_index`
- **vector**: 384-dim embedding
- **payload**: `source`, `path`, `chunk`, `hash`, `text`

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources
2. Computes a 16-char hex digest per document
3. Compares against cached hashes — only changed/new docs are indexed
4. Detects deleted files (keys in cache but not on disk) and removes their points from [Qdrant](/06-learning/how-rag-works)
5. A `--reset` flag wipes the collection and re-indexes everything

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search |

The FastAPI server (`server.py`) listens on `orin-nano`. The sync client connects via `RAG_URL` (configured in `config.py`). Qdrant itself binds to `localhost:6333` — it is not exposed externally.

### API Request Shapes

**Index request:**
```json
{"docs": [{"source": "homelab-iac", "path": "README.md", "text": "..."}], "reset": false}
```

**Search request:**
```json
{"query": "how to configure wireguard", "limit": 5}
```

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every user query automatically includes RAG search as a grounding tool — the agent always retrieves relevant context before responding. It sits alongside `wiki_search`, `read_file`, `grep_repo`, and other core tools that form the agent's knowledge baseline.

### Running the Sync

The sync is invoked as a tool (`TOOL_NAME = "sync_rag"`) within the Raphael tool registry. It can be triggered manually or on a schedule. The node label is resolved by matching `RAG_URL`'s hostname against `lab-runner/inventory.json`.

### Deployment Steps

1. **Qdrant** runs as a service on `orin-nano` (port 6333)
2. **server.py** runs as a FastAPI app on `orin-nano`, connecting to local Qdrant
3. **FastEmbed cache** is pre-populated at `/opt/raphael-rag/cache`
4. **sync_rag.py** runs from the control node, pushing documents over HTTP
5. Collection auto-creates on first server start via `ensure_collection()`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — fetching relevant docs at query time and injecting them into an LLM prompt so answers are grounded in real data |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for semantic chunking of source files |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without needing a GPU or API call |
| **BGE** | BAAI General Embeddings — a family of embedding models from Beijing Academy of AI; `bge-small-en-v1.5` is the small English variant used here |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical direction, 1 = orthogonal |
| **Sidecar** | A companion process running alongside another service (here, RAG runs beside the main Raphael agent) |
| **Upsert** | Update or insert — if the point ID exists, update it; otherwise create it |
| **Top-K** | Returning the K most similar results from a search (default 5 in this system) |
| **SHA-256** | A cryptographic hash function producing a 256

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:46 PM EST.*
