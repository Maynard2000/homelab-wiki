# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is consumed by other Raphael components (wiki planner, lab-runner tools, sync pipelines) that need context-aware answers from indexed knowledge bases.

---

## 1. What Is Installed & Configured

| Component | Detail |
|-----------|--------|
| **Node** | `orin-nano` |
| **Framework** | FastAPI (Python) |
| **Embedding Model** | `BAAI/bge-small-en-v1.5` via FastEmbed |
| **Vector DB** | Qdrant (`localhost:6333`) |
| **Collection** | `homelab_knowledge` — 384-dim, cosine |
| **Model Cache** | `/opt/raphael-rag/cache` |
| **Deployment** | Ansible: `migrate-tier0-to-orin-nano.yml` |

---

## 2. What Each Component Does (Plain English)

### FastAPI Application (`server.py`)

The app exposes three HTTP endpoints:

- **`GET /health`** — Returns status, node name (`orin-nano`), model identifier, and the current point count in Qdrant. Useful for monitoring and uptime checks.
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same `source`/`path` pair so re-indexed documents don't accumulate duplicates.
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix (`"Represent this sentence for searching relevant passages: "`), queries Qdrant for the nearest vectors, and returns ranked results with source metadata.

### Text Chunking (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The chunker is Markdown-aware: it keeps headings attached to their following content and avoids splitting on short fragments. Oversized blocks are split with a sliding window.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` origin tag before embedding, giving the model spatial context. The `BAAI/bge-small-en-v1.5` model produces 384-dimensional vectors cached locally at `/opt/raphael-rag/cache`.

### Incremental Sync & Stale Deletion

The `_delete_doc_points` function removes all Qdrant points matching a given `source`/`path` pair before re-indexing. Recent commits added:

- **Deleted document path propagation** — `sync_rag` now sends deleted document paths so stale vectors are purged.
- **OtterWiki inclusion** — `sync_rag` and Qdrant sync now run on every commit, including OtterWiki content.

### Harness Integration

The RAG server feeds the 4-phase harness state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`). Recent refactoring extracted this state machine from the harness, and `rag_search` is kept inline when verified lessons match, reducing latency for known queries.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook `migrate-tier0-to-orin-nano.yml`, which templates `server.py` with the correct `qdrant_port` and `rag_root` variables, then places it on the Orin Nano.

### Data Flow

1. **Indexing**: A sync pipeline (e.g., `sync_rag`) sends documents to `POST /index`. The server chunks, embeds, and upserts vectors into Qdrant.
2. **Querying**: A consumer (wiki planner, lab-runner) sends a query to `POST /search`. The server embeds the query, performs a nearest-neighbor search in Qdrant, and returns ranked chunks.
3. **Cleanup**: Deleted documents are communicated via path lists, triggering `_delete_doc_points` to remove orphaned vectors.

### Key Ports & Paths

- **Qdrant**: `localhost:6333` (HTTP API)
- **Model cache**: `/opt/raphael-rag/cache`
- **Collection**: `homelab_knowledge` (384-dim, cosine distance)

### Recent Hardening

- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe operations during RAG-assisted execution.
- **2-stage stall abort** and **ticket dedup** with max-seq IDs and secret redaction added to the watchdog/ticket system.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs via vector search, then feed them to an LLM for grounded answers. This server is the retrieval layer. |
| **API** | Application Programming Interface | The HTTP contract (`/health`, `/index`, `/search`) that lets other services consume the RAG server. |
| **DB** | Database | Qdrant acts as the vector database storing embedded document chunks. |
| **KV-cache** | Key-Value Cache | FastEmbed caches model weights locally to avoid re-downloading on every restart. |
| **LLM** | Large Language Model | The downstream consumer of RAG results; this server doesn't run an LLM itself. |
| **NLP** | Natural Language Processing | The broader field encompassing text embedding and semantic search. |
| **ORM** | Object-Relational Mapping | Not used here, but Qdrant's Python client provides a similar typed interface for vector operations. |
| **TTS** | Text-to-Speech | A separate sidecar (`tts_adapter_server.py`) on the same node; not part of RAG but shares the Orin Nano. |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys this service is part of the homelab's IaC. |
| **Cosine Distance** | Cosine Similarity Metric | Measures angular difference between vectors; chosen because it works well with normalized embeddings from BGE models. |
| **Upsert** | Update or Insert | Qdrant operation that inserts new points or updates existing ones by ID, preventing duplicates. |
| **FastAPI** | FastAPI Web Framework | A modern Python web framework chosen for its async support, auto-docs, and Pydantic integration. |
| **Pydantic** | Pydantic Data Validation | Used to define request/response schemas (`DocItem`, `IndexReq`, `SearchReq`) with automatic validation. |
| **FastEmbed** | FastEmbed Embedding Library | A lightweight library for running embedding models locally without heavy dependencies like PyTorch. |
| **BGE** | BAAI General Embedding | The specific embedding model family (`bge-small-en-v1.5`) optimized for retrieval tasks with a query prefix convention. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:54 AM EST.*
