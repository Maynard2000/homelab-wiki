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
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with their source metadata.

### Chunking Strategy (`chunk_markdown`)

Documents are split on double-newlines into blocks. Short blocks (< 90 chars) and headings are merged with the following block to preserve context. Blocks are then packed into ~900-character chunks with a 140-character overlap to avoid losing meaning at boundaries. Oversized blocks are split with the same overlap step.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` origin tag before embedding. The `BAAI/bge-small-en-v1.5` model (via FastEmbed) produces 384-dimensional vectors. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, ensuring idempotent upserts. A normalized SHA-256 hash of whitespace-collapsed text is stored as a `hash` payload field for change detection.

### Qdrant Vector Database

Qdrant runs locally on `orin-nano` at port `6333`. The collection `homelab_knowledge` uses cosine distance over 384-dim vectors. The `ensure_collection()` function auto-creates the collection on startup if it doesn't exist.

### TTS Adapter (`tts_adapter_server.py`)

A companion FastAPI sidecar on `orin-nano` that bridges to a GPT-SoVITS backend (port `9880`). It exposes:

- **`GET /health`** — Reports engine status, active voice profile, and loaded weight filenames.
- **`POST /v1/audio/speech`** — Accepts text, applies cadence normalization (Sage-style punctuation), syncs GPT/SoVITS weights if changed, and streams WAV audio back. Uses a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with a reference audio clip for voice cloning.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto `orin-nano`, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}`. The model cache path and Qdrant URL are injected at deploy time.

### Data Flow

1. **Sync pipeline** (`sync_rag`) reads markdown files from OtterWiki and other sources, then POSTs them to `/index`.
2. **Incremental sync** sends deleted document paths so stale vectors are purged.
3. **RAG search** (`rag_search`) is called inline when verified lessons match, querying `/search` for context.
4. **Harness state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) orchestrates tool calls including RAG lookups.

### Port Summary

| Service | Port |
|---------|------|
| Qdrant | `6333` |
| TTS Adapter | (FastAPI default) |
| GPT-SoVITS Backend | `9880` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Core pattern: fetch relevant docs before generating answers |
| **API** | Application Programming Interface | The HTTP contract other services use to query knowledge |
| **TTS** | Text-to-Speech | Companion service giving Raphael a voice |
| **KV-cache** | Key-Value Cache | Not used here, but relevant to LLM inference on Orin Nano |
| **MD5** | Message Digest 5 | Used for deterministic point IDs (not security) |
| **SHA** | Secure Hash Algorithm | SHA-256 used for content-change detection |
| **AST** | Abstract Syntax Tree | Referenced in code-trained embedding contexts |
| **IaC** | Infrastructure as Code | Ansible playbooks deploy this service declaratively |
| **Cosine** | Cosine Similarity | Distance metric for comparing embedding vectors |
| **FastEmbed** | Lightweight embedding library | Runs BGE models without heavy GPU dependencies |
| **Sidecar** | Companion service pattern | RAG and TTS run alongside the main Raphael agent |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:50 PM EST.*
