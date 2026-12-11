# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is consumed by other Raphael components (wiki planner, lab-runner tools, sync pipelines) that need context-aware answers from indexed knowledge bases.

Recent work has focused on **incremental sync** (deleted document paths are now sent during `sync_rag`), **OtterWiki inclusion** in the sync pipeline, and a **4-phase harness state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) that governs how the RAG server is invoked during automated operations.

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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same `source`/`path` pair to prevent duplicates.
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with source metadata.

### Chunking Logic (`chunk_markdown`)

Documents are split on double-newlines into blocks. Short blocks (< 90 chars) or headings are merged with the next block to preserve context. Blocks exceeding 900 characters are further split with a 140-character overlap to avoid losing meaning at chunk boundaries.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` tag before embedding, giving the model positional context. The `BAAI/bge-small-en-v1.5` model (384 dimensions) is loaded via **FastEmbed** and cached at `/opt/raphael-rag/cache`. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.

### Qdrant Vector Database

Qdrant runs locally on port **6333**. The collection `homelab_knowledge` uses cosine distance. Each stored point carries a payload with `source`, `path`, `chunk` index, a normalized SHA-256 hash (first 16 chars), and the raw chunk text.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto the Orin Nano, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant endpoint. The service starts automatically and calls `ensure_collection()` at boot to create the collection if it doesn't already exist.

### Sync Pipeline Integration

The `sync_rag` pipeline (triggered on every commit) sends documents to `POST /index`. Recent changes include:

- **Deleted document paths** are now sent during incremental sync, allowing the server to remove stale points.
- **OtterWiki** is included in the sync scope, expanding the indexed knowledge base.

### Harness State Machine

The 4-phase harness (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) governs automated operations that invoke the RAG server. The `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.

### Data Flow Summary

1. **Git commit** triggers `sync_rag` → sends docs to `POST /index`
2. Server chunks, embeds, and upserts into Qdrant
3. Raphael components query `POST /search` for context-aware answers
4. `GET /health` provides monitoring and point-count verification

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Core pattern: retrieve relevant docs from Qdrant, feed them to an LLM for grounded answers |
| **API** | Application Programming Interface | The HTTP contract (`/health`, `/index`, `/search`) that all consumers use |
| **DB** | Database | Qdrant serves as the vector database storing embeddings |
| **LLM** | Large Language Model | Downstream consumer of RAG search results for context-aware generation |
| **MD5** | Message Digest 5 | Used for deterministic point IDs (idempotent upserts) |
| **SHA** | Secure Hash Algorithm | SHA-256 normalized hash stored in payload for dedup verification |
| **IaC** | Infrastructure as Code | Ansible playbooks deploy and configure the service declaratively |
| **AST** | Abstract Syntax Tree | Referenced in code-trained embedding contexts for code-aware chunking |
| **KV-cache** | Key-Value Cache | Related concept in LLM inference; not used here but relevant to Orin Nano resource management |
| **TTS** | Text-to-Speech | The co-located `tts_adapter_server.py` on Orin Nano shares the same node resources |
| **OOM** | Out of Memory | Critical concern on Orin Nano's constrained RAM; model caching and chunk sizing prevent OOM |
| **TTL** | Time to Live | Not explicitly used, but relevant for cache invalidation strategies in sync pipelines |
| **Cosine Distance** | — | Similarity metric for 384-dim vectors; values range 0 (identical) to 2 (opposite) |
| **FastEmbed** | — | Lightweight Python library for running embedding models without heavy frameworks like PyTorch |
| **Sidecar** | — | Architecture pattern: RAG server runs alongside other services on the same node, sharing resources |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:26 PM EST.*
