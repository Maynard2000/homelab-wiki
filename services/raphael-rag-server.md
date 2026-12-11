# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is designed to be consumed by other Raphael components (wiki planner, lab-runner tools, sync pipelines) that need context-aware answers from indexed knowledge bases.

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
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix (`"Represent this sentence for searching relevant passages: "`), queries Qdrant for the nearest vectors, and returns ranked passages with scores, source, and path.

### Embedding Pipeline

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server needed. It produces 384-dimensional vectors. The model weights are cached at `/opt/raphael-rag/cache` so they survive restarts without re-downloading.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It intelligently keeps headings attached to their body text and handles oversized blocks by sliding-window splitting. This ensures no context is lost at chunk boundaries.

### Point Identity & Deduplication

Each chunk gets a deterministic MD5-based ID from `source:path:chunk_index`. A normalized SHA-256 hash (whitespace-collapsed, first 16 chars) is stored in the payload for content-change detection. The `_delete_doc_points()` helper filters Qdrant by `source` and `path` fields before re-indexing, preventing stale duplicates.

### Incremental Sync

Recent commits show the sync pipeline now sends **deleted document paths** during incremental `sync_rag` runs, and includes **OtterWiki** as a synced source. This means the RAG index stays current with wiki changes without requiring full rebuilds.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is deployed via the Ansible playbook `migrate-tier0-to-orin-nano.yml`, which templates the server file with the correct Qdrant port and cache path, then sets it up as a service on the Orin Nano.

### Data Flow

1. **Indexing**: A sync script (or manual call) POSTs documents to `/index`. The server chunks → embeds → upserts into Qdrant.
2. **Querying**: Raphael's harness or wiki planner POSTs a query to `/search`. The server embeds the query → vector search → returns ranked passages.
3. **Health**: Monitoring hits `/health` to confirm the service and Qdrant are alive.

### Key Ports & Paths

- **Qdrant**: `localhost:6333` (same-node, no network exposure)
- **RAG server**: FastAPI default (typically `:8000`, bound locally)
- **Cache**: `/opt/raphael-rag/cache` (model weights)
- **Collection**: `homelab_knowledge` (384-dim, cosine distance)

### Integration with Harness

Recent commits show the RAG server integrates with the harness's 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`). The `rag_search` tool is kept inline when verified lessons match, enabling fast context retrieval during automated lab operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Core pattern: retrieve relevant docs, then feed them to an LLM for grounded answers |
| **API** | Application Programming Interface | The HTTP contract other services use to query/index knowledge |
| **DB** | Database | Qdrant serves as the vector database storing embeddings |
| **MD5** | Message Digest 5 | Used for deterministic point IDs (fast, not security-critical) |
| **SHA** | Secure Hash Algorithm | SHA-256 used for content-change detection in chunk payloads |
| **BGE** | BAAI General Embedding | The embedding model family (`bge-small-en-v1.5`) producing 384-dim vectors |
| **TTS** | Text-to-Speech | Separate service (`tts_adapter_server.py`) on same node; not RAG but shares infrastructure |
| **KV-cache** | Key-Value Cache | Not used here, but relevant to LLM inference on Orin Nano for context windows |
| **IaC** | Infrastructure as Code | Ansible playbooks deploy and configure this service reproducibly |
| **Cosine** | Cosine Similarity | Distance metric for vector search—measures angle between embeddings |
| **FastEmbed** | (library name) | Lightweight Python library for running embedding models without heavy dependencies |
| **Pydantic** | (library name) | Validates request/response schemas for the FastAPI endpoints |
| **Upsert** | Update or Insert | Qdrant operation that creates or replaces a point by ID |
| **Sidecar** | Sidecar Service | Architecture pattern: RAG runs alongside other services on the same node |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:09 AM EST.*
