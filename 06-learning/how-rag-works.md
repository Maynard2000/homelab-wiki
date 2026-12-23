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

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded.

### Embedding Model

The server uses **FastEmbed** with the model `BAAI/bge-small-en-v1.5`, producing 384-dimensional vectors. The model cache lives at `/opt/raphael-rag/cache`. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended at search time to align with BGE's asymmetric retrieval design.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It respects markdown structure by:

- Keeping headings attached to their following content
- Merging short blocks (<90 chars) with adjacent blocks
- Sliding-window splitting for oversized blocks

Each chunk is stored with metadata: `source`, `path`, `chunk` index, a normalized `hash`, and the raw `text`.

### Incremental Sync & Deletion Detection

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources
2. Compares each file's hash against the cache
3. Only sends **changed or new** files to the server
4. Detects **deleted** files (keys present in old cache but absent in new) and removes their vectors from [Qdrant](/06-learning/how-rag-works)

The server's `_delete_doc_points()` function filters Qdrant by `source` + `path` to surgically remove stale entries before upserting fresh ones.

### Vector Store

Qdrant runs locally on `orin-nano` at `localhost:6333`. The collection is named `homelab_knowledge` and uses cosine distance. Points are identified by an MD5 hash of `source:path:chunk_index`.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or full reset) |
| `/search` | POST | Cosine similarity search |
| Qdrant | TCP | `localhost:6333` (REST/gRPC) |

### Server Deployment

`server.py` is a FastAPI application deployed on `orin-nano`. It initializes the Qdrant collection on startup via `ensure_collection()`. The server is typically managed as a systemd service on the Orin Nano edge device.

### Sync Client Invocation

`sync_rag.py` is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It reads `RAG_URL` and `WIKI_HOST` from `config.py`, resolves the node label from `lab-runner/inventory.json`, and POSTs JSON payloads to the server's `/index` endpoint. The `reset=True` flag triggers a full collection rebuild.

### Integration with Raphael Agent

The `capability_gate.py` module includes `rag_search` in its `CORE_GROUNDING_TOOLS` tuple, meaning every Raphael interaction automatically has RAG search available. When the agent receives a user query, it can call `rag_search` to retrieve relevant chunks before composing its answer — ensuring responses are grounded in actual infrastructure state rather than hallucinated.

### Playbook Reference

The migration playbook `migrate-tier0-to-orin-nano.yml` handles deploying Qdrant and the RAG stack to the Orin Nano, importing `QdrantClient`, `PointStruct`, and `VectorParams` for collection setup.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents at query time and injects them into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — the AI model (e.g., GPT, Claude) that generates text based on prompts |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking of code files |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies |
| **BGE** | BAAI General Embeddings — a family of embedding models by Beijing Academy of AI; `bge-small-en-v1.5` produces 384-dim vectors |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional vectors |
| **Cosine Similarity** | A measure of similarity between two vectors based on the cosine of the angle between them (1 = identical, 0 = orthogonal) |
| **Sidecar** | A secondary service running alongside a primary service, providing supplementary capability (here, knowledge retrieval) |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection |
| **Top-K** | Retrieving the K most relevant results from a search (default 5 in this system) |
| **Overlap** | When chunking, repeating a portion of the previous chunk at the start of the next to preserve context at boundaries |
| **Payload** | Metadata stored alongside a vector in Qdrant (source, path, chunk text) enabling filtered retrieval |
| **Dual-Index** | Maintaining both a vector index (semantic search) and a structural index (dependency graph) for code-aware retrieval |
| **Capability Gate** | Raphael's routing layer that determines which tools are available for a given user prompt |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:26 PM EST.*
