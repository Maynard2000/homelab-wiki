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

### Key Hosts & Services

| Host | Role |
|------|------|
| `orin-nano` | RAG server + Qdrant vector DB |
| Control node | Runs `sync_rag.py` client |

### Embedding Model

The server uses **BAAI/bge-small-en-v1.5** via the FastEmbed library. This produces 384-dimensional vectors. A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for better retrieval accuracy — a BGE-specific convention.

### Chunking Strategy

The `chunk_markdown()` function in `server.py` splits documents into ~900-character chunks with 140-character overlap. It's markdown-aware: headings and short blocks are merged with the following block to preserve context. Oversized blocks are split with the configured step size.

### Document Sources & Filtering

`sync_rag.py` collects files from three origins:

| Source | Method |
|--------|--------|
| `homelab-iac` | Local filesystem scan |
| `lab-runner` | Local filesystem scan |
| `otterwiki` | SSH to wiki host, read `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, and `qdrant_storage` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is hashed (SHA-256, first 16 chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each sync run:

1. Documents whose hash changed are re-indexed.
2. Documents whose hash is unchanged are skipped.
3. Documents that previously existed but are now gone are deleted from [Qdrant](/06-learning/how-rag-works) via filtered point deletion.

A `--reset` flag wipes the entire collection and re-indexes everything from scratch.

### Qdrant Collection

The collection is named `homelab_knowledge`. Each point stores:

- **Vector**: 384-dim embedding from [FastEmbed](/06-learning/how-rag-works)
- **Payload**: `source`, `path`, `chunk` index, `hash`, and the raw `text`

Point IDs are deterministic MD5 hashes of `"{source}:{path}:{chunk_index}"`, enabling idempotent upserts.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | Status, model name, point count |
| `POST /index` | Upsert documents (or reset) |
| `POST /search` | Query with cosine similarity |

Qdrant itself listens on `localhost:6333` on `orin-nano`. The FastAPI server connects to it locally — no external exposure needed.

### Server Setup

The server (`server.py`) is a FastAPI app deployed on `orin-nano`. Key environment setup:

- `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache` so the model is cached on disk and doesn't re-download on restart.
- On startup, `ensure_collection()` creates the `homelab_knowledge` collection if it doesn't exist, with `COSINE` distance and 384-dim vectors.

### Client Wiring

`sync_rag.py` reads `RAG_URL` from `config.py` to locate the server. It POSTs JSON to `{RAG_URL}/index` with the document list. The wiki source is fetched via SSH (`run_ssh`) to the wiki host, executing a Python one-liner that reads all `.md` files and returns them as JSON.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple. This means every user query automatically includes RAG search as a grounding tool — the agent retrieves relevant chunks before composing its answer, ensuring responses are based on actual infrastructure state rather than hallucinated context.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG stack to `orin-nano`, importing `PointStruct`, `VectorParams`, and setting the FastEmbed cache environment variable as part of the Ansible task configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents at query time and injecting them into an LLM prompt so answers are grounded in real data. |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts. |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without needing a GPU or heavy frameworks. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI; `bge-small-en-v1.5` is the small English variant used here. |
| **Cosine Similarity** | A measure of how similar two vectors are (0 to 1), based on the angle between them. Used to rank retrieved chunks by relevance. |
| **Chunk** | A slice of a document (here ~900 chars) embedded and stored individually so retrieval can return precise passages. |
| **Overlap** | A small repeated region between consecutive chunks (140 chars here) to avoid losing context at chunk boundaries. |
| **Upsert** | Update or insert — if a point already exists it's replaced; otherwise it's created. |
| **Payload** | Metadata stored alongside a vector in Qdrant (source, path, text, etc.) returned with search results. |
| **Sidecar** | A helper service running alongside the main application, providing a supporting capability (here, knowledge retrieval). |
| **Capability Gate** | A module that evaluates which tools the agent should invoke for a given prompt before execution

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:25 AM EST.*
