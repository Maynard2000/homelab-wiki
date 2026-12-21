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
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `_collect_repo_docs()` |
| `lab-runner` | `~/lab-runner` | `_collect_repo_docs()` |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | `_collect_wiki_docs()` via SSH |

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are explicitly excluded. All text passes through `redact_text()` before indexing.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5`, producing 384-dimensional vectors. The model cache lives at `/opt/raphael-rag/cache`. For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the BGE model's recommended asymmetric retrieval pattern.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It uses a smart block-merging approach:

- Splits on double newlines into raw blocks
- Merges short blocks (<90 chars) and heading blocks with the next block
- For oversized blocks, applies sliding-window chunking with the configured overlap

Each chunk is embedded with its source metadata prepended: `[source/path]\n{chunk_text}`.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` and uses **cosine distance** for similarity. Each point stores:

- **id**: MD5 hash of `source:path:chunk_index`
- **vector**: 384-dim embedding
- **payload**: `source`, `path`, `chunk` index, normalized `hash`, and raw `text`

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources
2. Computes a 16-char hex digest per document
3. Compares against cached hashes — only changed/new docs are sent to `/index`
4. Detects deleted files (keys in cache but not in current collection) and removes them from [Qdrant](/glossary#qdrant)
5. Supports a `--reset` flag for full re-index

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset collection) |
| `/search` | POST | Cosine similarity search, returns top-K |

The server binds to `orin-nano` and is accessed via the `RAG_URL` config variable. Qdrant itself listens on port `6333` (localhost only).

### Server Setup

`server.py` is a FastAPI application. On startup it calls `ensure_collection()` which creates the `homelab_knowledge` collection if it doesn't exist. The embedder is initialized once at module load. The `FASTEMBED_CACHE_PATH` environment variable is set to `/opt/raphael-rag/cache` to persist model weights across restarts.

### Sync Client

`sync_rag.py` runs on the control node (not `orin-nano`). It imports `RAG_URL` and `WIKI_HOST` from `config.py`. Wiki documents are fetched via SSH using `run_ssh()` with a 12-second timeout. The sync tool is registered as `TOOL_NAME = "sync_rag"` in the Raphael tool registry.

### Integration with Raphael Agent

The RAG search is invoked through the `rag_search` tool in the Raphael agent pipeline. The `capability_gate.py` module classifies incoming prompts — when a user asks about lessons, incidents, OOM events, or root causes, the gate routes to `rag_search` alongside `read_file` and `grep_repo`. The search returns the top-K most relevant chunks, which are injected into the LLM prompt as grounding context before the model generates a response.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` handles deploying the RAG stack to `orin-nano`, including Qdrant client setup and environment configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before asking an LLM a question, so the answer is grounded in real data rather than just training weights. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Qwen) that generates text responses. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **FastAPI** | A Python web framework used to build the RAG server's HTTP API. |
| **FastEmbed** | A lightweight Python library for generating text embeddings (vector representations of text). |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors — smaller distance means more similar content. |
| **Sidecar** | A helper service running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **SHA-256** | A cryptographic hash function used to detect file changes by comparing content digests. |
| **Top-K** | The number of most-similar results returned from a vector search. |
| **Capability Gate** | A classifier in Raphael that determines whether a user prompt needs live data retrieval (and which tools to invoke) versus pure reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:50 AM EST.*
