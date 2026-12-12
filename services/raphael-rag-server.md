# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **`orin-nano`** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is consumed by other Raphael components (wiki planner, lab-runner tools, sync pipelines) that need context-aware answers from indexed knowledge bases.

Recent work has focused on **incremental sync** (deleted document paths are now sent during `sync_rag`), **OtterWiki inclusion** in the sync pipeline, a **4-phase harness state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), and a **2-stage stall abort** with ticket deduplication and secret redaction in the watchdog system.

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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same source/path pair via `_delete_doc_points`.
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with source metadata.

### Chunking Logic (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The splitter is markdown-aware: it keeps headings attached to their following content and avoids splitting on short fragments. Oversized blocks are windowed with the configured step size.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` tag before embedding, giving the model provenance context. The `BAAI/bge-small-en-v1.5` model produces 384-dimensional vectors. Point IDs are deterministic MD5 hashes of `source:path:index`, ensuring idempotent upserts.

### Qdrant Vector Database

Qdrant runs locally on `orin-nano` at port `6333`. The single collection `homelab_knowledge` uses cosine distance. Each point stores the source, path, chunk index, a normalized SHA-256 hash (for dedup detection), and the raw text.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto `orin-nano`, substituting the Qdrant port and cache root from Ansible variables. The collection is auto-created on first import via `ensure_collection()`.

### Data Flow

1. **Sync pipeline** (`sync_rag`) reads markdown files from OtterWiki and other sources.
2. It POSTs batches to `/index` with `source`, `path`, and `text` fields.
3. Deleted document paths are now sent so stale vectors are purged incrementally.
4. Consumers call `/search` with a natural-language query and receive ranked chunks.

### Related Services on `orin-nano`

The RAG server coexists with the **TTS Adapter** (`tts_adapter_server.py`), which proxies speech synthesis to a GPT-SoVITS backend on port `9880`. Both are FastAPI sidecars deployed via the same Ansible playbook pattern.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs, then feed them to an LLM for grounded answers. This server is the "retrieval" half. |
| **API** | Application Programming Interface | The HTTP contract (`/health`, `/index`, `/search`) that lets other services consume embeddings without knowing internals. |
| **DB** | Database | Qdrant is a specialized vector database optimized for similarity search rather than relational queries. |
| **KV-cache** | Key-Value Cache | In LLM inference, cached attention keys. Not used here, but relevant when the retrieved chunks are fed to the LLM. |
| **MD5** | Message Digest 5 | Used for deterministic point IDs so re-indexing the same document is idempotent (no duplicates). |
| **SHA-256** | Secure Hash Algorithm 256-bit | Stored per chunk to detect content drift even when the file path stays the same. |
| **TTS** | Text-to-Speech | The adjacent service on `orin-nano` that converts Raphael's text responses into audio. |
| **AST** | Abstract Syntax Tree | A tree representation of code structure; mentioned in past threads for code-aware chunking strategies. |
| **IaC** | Infrastructure as Code | The Ansible playbooks that deploy and configure this service are the IaC layer. |
| **Cosine** | Cosine Distance/Similarity | The metric Qdrant uses to rank vector similarity—measures the angle between embeddings, ignoring magnitude. |
| **FastEmbed** | Fast Embedding library | A lightweight Python library that runs embedding models locally without needing a GPU server or API call. |
| **Sidecar** | Sidecar pattern | A lightweight service deployed alongside another to provide a single capability (here: semantic search) without bloating the main application. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:56 PM EST.*
