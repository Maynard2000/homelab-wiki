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

### Document Sources

| Source | Location | Collected By |
|--------|----------|-------------|
| `homelab-iac` | `~/homelab-iac` | `_collect_repo_docs()` |
| `lab-runner` | `~/lab-runner` | `_collect_repo_docs()` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | `_collect_wiki_docs()` via SSH |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5`, producing 384-dimensional vectors. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time to align query and document embeddings per the BGE convention. The model cache lives at `/opt/raphael-rag/cache`.

### Chunking Strategy

`chunk_markdown()` splits documents into ~900-character chunks with 140-character overlap. It respects markdown structure by:

- Splitting on double-newline paragraph boundaries
- Keeping headings attached to their following content
- Merging blocks shorter than 90 characters with the previous block
- Sliding-window splitting for oversized blocks

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources
2. Computes a 16-character hex digest per document
3. Compares against cached hashes — only changed/new docs are sent to `/index`
4. Detects deleted files (keys in cache but not in current scan) and removes their points from [Qdrant](/06-learning/how-rag-works)
5. A `--reset` flag wipes the collection and re-indexes everything

### Vector Store

Qdrant runs on `orin-nano` at `localhost:6333`. The collection `homelab_knowledge` uses cosine distance. Each point stores:

- **id**: MD5 of `source:path:chunk_index`
- **vector**: 384-dim embedding
- **payload**: `source`, `path`, `chunk`, `hash`, `text`

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset collection) |
| `/search` | POST | Cosine similarity search, returns top-K |

The server is a FastAPI app titled "Raphael RAG Sidecar (Orin Nano)". Qdrant listens on port `6333` locally. The `RAG_URL` config variable on the control node points to the server's address.

### Sync Invocation

The `sync_rag` tool is registered in the Raphael tool registry. It can be invoked with `reset=True` for a full rebuild. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Capability Gate Integration

`capability_gate.py` routes user prompts to the appropriate tool. When keywords like "lesson", "incident", or "root cause" appear, the gate classifies the intent as `ACTION_AVAILABLE` and matches `rag_search` alongside `read_file` and `grep_repo`. This ensures RAG is consulted for historical and diagnostic questions without requiring explicit user invocation.

### Playbook Deployment

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles initial setup on `orin-nano`, installing Qdrant dependencies (`qdrant-client`, `fastembed`) and configuring the environment. The server process runs persistently, with `ensure_collection()` called at startup to create the collection if it doesn't exist.

### Redaction

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials never enter the vector store. This applies uniformly to repo files and wiki content fetched via SSH.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model that generates text based on prompts; limited to its training data without RAG. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG pipelines. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **Qdrant** | An open-source vector database that stores embeddings and performs fast approximate nearest-neighbor search. |
| **Cosine Similarity** | A measure of how similar two vectors are (0 to 1), used here to rank retrieved chunks by relevance to the query. |
| **FastAPI** | A modern Python web framework used to expose the RAG server's HTTP endpoints. |
| **SHA-256** | A cryptographic hash function used to detect file changes between sync runs. |
| **Sidecar** | An architectural pattern where a supporting service runs alongside the main application, here providing knowledge retrieval to the Raphael agent. |
| **Top-K** | The number of most-relevant results returned from a vector search (default 5 in this system). |
| **Overlap** | A sliding-window technique where consecutive chunks share some trailing/leading text to preserve context at boundaries. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:28 AM EST.*
