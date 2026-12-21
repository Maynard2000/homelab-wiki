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

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files such as `inventory.json` and `static/sw.js` are explicitly excluded.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5`, producing 384-dimensional vectors. The model cache lives at `/opt/raphael-rag/cache`. At query time, a prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to improve retrieval quality (BGE convention).

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It respects paragraph boundaries and keeps short blocks (headings, separators) attached to the following content. Oversized blocks are split with the configured step size.

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources.
2. Computes a 16-character hex digest per document.
3. Compares against the previous cache — only changed or new documents are sent to the server.
4. Detects deleted files (keys present in old cache but absent from current scan) and removes their vectors from [Qdrant](/06-learning/how-rag-works).
5. Writes the updated hash cache.

A `reset=True` flag forces a full re-index, deleting the entire Qdrant collection first.

### Server Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert or reset document vectors |
| `/search` | POST | Cosine similarity search, returns top-K chunks |

The Qdrant collection is named `homelab_knowledge` and uses cosine distance. Each point stores `source`, `path`, `chunk` index, a normalized `hash`, and the raw `text`.

## 3. Deployment & Wiring

### Ports & Network

| Component | Host | Port |
|---|---|---|
| Qdrant | `orin-nano` (`localhost`) | `6333` |
| RAG server (FastAPI) | `orin-nano` | Configured via `RAG_URL` |

The server binds to `orin-nano` and Qdrant runs locally on the same device at `localhost:6333`. The `RAG_URL` is imported from `config.py` on the control node, so the sync client communicates over the network.

### Sync Client Execution

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It runs on the control node, collects documents locally for `homelab-iac` and `lab-runner`, and SSHes into the wiki host (`WIKI_HOST`) to collect OtterWiki markdown files. All collected text passes through `redact_text()` before indexing, ensuring secrets are stripped.

### Playbook Integration

The Ansible playbook `migrate-tier0-to-orin-nano.yml` handles initial deployment of Qdrant and the RAG stack to `orin-nano`, importing `QdrantClient`, `PointStruct`, and `VectorParams` for collection setup.

### Capability Gate Integration

The `capability_gate.py` module determines when RAG search should be triggered. When the user's prompt contains keywords like "lesson", "OOM", "status=9", "incident", or "root cause", the gate classifies the intent as `ACTION_AVAILABLE` and routes to `rag_search` alongside `read_file` and `grep_repo`. This prevents unnecessary vector lookups for purely conversational queries.

### Search Flow

When a query arrives at `/search`, the server:

1. Prepends the [BGE](/06-learning/how-rag-works) query prefix to the raw query string.
2. Embeds it using the same `bge-small-en-v1.5` model.
3. Queries Qdrant with cosine similarity, returning the top-K results (default 5).
4. Returns chunk text, source, and path for prompt injection.

The retrieved chunks are then injected into the LLM's context window by the Raphael agent, grounding its response in actual homelab documentation rather than training-data hallucinations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt to ground responses in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Qwen) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking and dependency analysis. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` is the lightweight English variant used here. |
| **FastEmbed** | A lightweight Python library for generating text embeddings, used here to vectorize document chunks on-device. |
| **Qdrant** | An open-source vector database that stores embeddings and performs fast similarity search. |
| **Cosine Similarity** | A measure of how similar two vectors are (0 to 1), used to rank retrieved chunks against the query. |
| **Sidecar** | An auxiliary service running alongside the main application, here providing knowledge retrieval without modifying the LLM itself. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:07 PM EST.*
