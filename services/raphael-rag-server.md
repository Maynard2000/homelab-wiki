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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same `source`/`path` pair before inserting fresh chunks.
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with their source metadata.

### Chunking Logic (`chunk_markdown`)

Documents are split on double-newlines into blocks. Short blocks (< 90 chars) and headings are merged with the following block to preserve context. Blocks are then packed into ~900-character chunks with 140-character overlap. Oversized blocks are split with a sliding window. This ensures no semantic boundary is lost at chunk edges.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` tag before embedding, giving the model spatial context. The `BAAI/bge-small-en-v1.5` model (384 dimensions) is loaded via FastEmbed with its cache at `/opt/raphael-rag/cache`. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.

### Qdrant Vector Store

Qdrant runs locally on port **6333**. The collection `homelab_knowledge` uses cosine distance over 384-dimensional vectors. Each point stores a payload with `source`, `path`, `chunk` index, a normalized content hash, and the raw text.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto the Orin Nano, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection. The collection is auto-created on first import via `ensure_collection()`.

### Sync Pipeline Integration

The `sync_rag` pipeline (triggered on every commit) now:

- Includes **OtterWiki** documents alongside other knowledge sources.
- Sends **deleted document paths** so stale vectors are purged from Qdrant during incremental syncs.
- Keeps `rag_search` inline when verified lessons match, avoiding unnecessary round-trips.

### Harness State Machine

Recent refactoring extracted a **4-phase state machine** that governs automated operations invoking the RAG server:

1. **PLAN** — Determine what action is needed.
2. **VALIDATE** — Check preconditions and safety invariants (including `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`).
3. **EXECUTE** — Perform the action (e.g., call `/search` or `/index`).
4. **UPDATE_STATE** — Record results, handle ticket deduplication, and enforce max-seq IDs.

The watchdog now implements a **2-stage stall abort**: if an operation stalls, it first attempts a soft retry, then escalates to a hard abort. Secret redaction ensures no credentials leak into logs or tickets.

### Data Flow Summary

```
Git commit → sync_rag pipeline → POST /index (chunks + embeddings)
                                      ↓
                               Qdrant (localhost:6333)
                                      ↓
Raphael tools → POST /search ← query embedding
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs via vector search, then feed them as context to an LLM. This server is the "R" in RAG. |
| **API** | Application Programming Interface | The HTTP contract (`/health`, `/index`, `/search`) that other services use to interact with the RAG server. |
| **DB** | Database | Qdrant is the vector database storing embeddings for semantic search. |
| **KV-cache** | Key-Value Cache | Not used directly here, but relevant to the LLM inference that consumes RAG results — cached attention keys speed up generation. |
| **MD5** | Message Digest 5 | Used to generate deterministic point IDs so upserts are idempotent (same doc + chunk = same ID). |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used for content hashing (normalized whitespace) to detect actual text changes vs. formatting-only edits. |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys this service is IaC — the server config lives in Git, not manual setup. |
| **AST** | Abstract Syntax Tree | Referenced in past threads for code-aware chunking; the current markdown chunker uses text blocks instead. |
| **MoE** | Mixture of Experts | Not used here, but relevant to the LLM models that consume RAG output — MoE architectures route tokens to specialized sub-networks. |
| **TTS** | Text-to-Speech | The `tts_adapter_server.py` on the same node is a separate service; RAG results can be spoken aloud via this adapter. |
| **OOM** | Out of Memory | A key risk when loading embedding models; the 384-dim `bge-small` model is deliberately small to avoid OOM on the Orin Nano's constrained RAM. |
| **TTL** | Time to Live | Not explicitly set here, but relevant to cache eviction policies if model cache or Qdrant points expire. |
| **Cosine Distance** | Cosine similarity metric | Measures angular distance between vectors; chosen because it's robust to document length differences. |
| **FastEmbed** | Lightweight embedding library | Provides the `TextEmbedding` class that loads and runs the BGE model locally without a full PyTorch serving stack. |
| **Upsert** | Update or Insert | Qdrant operation that inserts new points or replaces existing ones with the same ID — critical for idempotent syncs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:12 PM EST.*
