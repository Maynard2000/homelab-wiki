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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same source/path pair via `_delete_doc_points()`.
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and runs a vector similarity search against Qdrant. Returns the top-k matching chunks with their source metadata.

### Chunking Logic (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The algorithm:

- Splits on double-newlines into blocks.
- Merges tiny blocks (< 90 chars) or headings with the next block to preserve context.
- For oversized blocks, applies a sliding window with overlap so no semantic boundary is lost.

### Point Identity & Dedup

Each chunk gets a deterministic MD5-based ID from `source:path:chunk_index`. A normalized SHA-256 hash (whitespace-collapsed, first 16 hex chars) is stored as a `hash` payload field for content-change detection.

### Embedding Model

`BAAI/bge-small-en-v1.5` is a 384-dimensional sentence-transformer optimized for retrieval. FastEmbed runs it locally with no GPU dependency. The model weights are cached at `/opt/raphael-rag/cache` to avoid re-downloads on restart.

### Qdrant Vector Database

Qdrant runs locally on `orin-nano` at port `6333`. The collection `homelab_knowledge` uses cosine distance. On startup, `ensure_collection()` creates the collection if it doesn't exist.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto `orin-nano`, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}`. The rendered file sets `FASTEMBED_CACHE_PATH` and connects to Qdrant at the templated port (default `6333`).

### Data Flow

1. **Sync pipeline** (`sync_rag`) reads markdown files from OtterWiki and other sources.
2. It POSTs batches to `/index` with `source`, `path`, and `text` fields.
3. Deleted document paths are now sent during incremental sync so stale vectors are purged.
4. The wiki planner and lab-runner tools call `/search` to retrieve relevant context before generating responses.

### Sibling Service: TTS Adapter (`tts_adapter_server.py`)

Also on `orin-nano`, the TTS adapter provides text-to-speech via GPT-SoVITS. It exposes `/health` and `/v1/audio/speech`, proxies to a backend at `127.0.0.1:9880`, and manages voice profiles from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Core pattern: retrieve relevant docs, then feed them to an LLM for grounded answers |
| **API** | Application Programming Interface | The HTTP contract other services use to query/index knowledge |
| **DB** | Database | Qdrant stores and retrieves vector embeddings |
| **KV** | Key-Value | Qdrant's payload fields store source/path/hash metadata per point |
| **TTS** | Text-to-Speech | The sibling adapter converts text to audio via GPT-SoVITS |
| **IaC** | Infrastructure as Code | Ansible playbooks provision and template the service declaratively |
| **MD5** | Message Digest 5 | Used for deterministic point IDs (not security-critical, just uniqueness) |
| **SHA-256** | Secure Hash Algorithm 256-bit | Content fingerprint for detecting changed chunks |
| **AST** | Abstract Syntax Tree | Referenced in code-trained embedding contexts for structured code chunks |
| **Cosine** | Cosine Similarity | Distance metric for comparing embedding vectors (1 = identical) |
| **FastEmbed** | Lightweight embedding library | Runs BGE models locally without heavy ML frameworks |
| **BGE** | BAAI General Embedding | The specific model family (`bge-small-en-v1.5`) used for retrieval |
| **Upsert** | Update or Insert | Qdrant operation that creates or replaces a point in one call |
| **Sidecar** | Auxiliary service pattern | RAG server runs alongside the main Raphael agent, not as the primary process |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:10 AM EST.*
