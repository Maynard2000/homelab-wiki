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
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, then performs a nearest-neighbor search in Qdrant and returns matching chunks with their source metadata.

### Chunking Logic (`chunk_markdown`)

Documents are split on double-newlines into blocks. Small blocks (< 90 chars), headings, and horizontal rules are merged with the next block to preserve context. Blocks are then packed into ~900-character chunks with a 140-character overlap to avoid losing meaning at chunk boundaries. Oversized blocks are split with a sliding window.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` tag before embedding, giving the model provenance context. The `BAAI/bge-small-en-v1.5` model produces 384-dimensional vectors. A SHA-256 hash of the normalized chunk text is stored as a `hash` field for deduplication. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`.

### Qdrant Vector Database

Qdrant runs locally on `orin-nano` at port **6333**. The single collection `homelab_knowledge` uses cosine distance. The `ensure_collection()` function runs at startup and creates the collection if it doesn't exist.

### TTS Adapter Sidecar (`tts_adapter_server.py`)

A companion FastAPI service on `orin-nano` that bridges the Raphael voice interface to a **GPT-SoVITS** backend (port **9880**). Key behaviors:

- **`GET /health`** — Reports engine status, active voice profile, and loaded weight filenames.
- **`POST /v1/audio/speech`** — Accepts text, normalizes it to Raphael's "Sage cadence" (e.g., `"Confirmed, analysis complete."`), syncs GPT/SoVITS weights if changed, then streams WAV audio back.
- Voice profile is loaded from `/opt/gpt-sovits/custom_weights/best_voice_profile.json` with a hardcoded `DEFAULT_PROFILE` fallback (reference audio: `sage_0026_trim.wav`, speed factor 1.06).
- DSP config lives at `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is provisioned via the Ansible playbook **`migrate-tier0-to-orin-nano.yml`**, which templates `server.py` with the correct `rag_root` and `qdrant_port` variables, writes it to disk, and ensures the FastEmbed cache directory exists at `/opt/raphael-rag/cache`.

### Data Flow

1. **Sync pipelines** (`sync_rag`) send documents to `POST /index` with `source` and `path` metadata.
2. The server chunks, embeds, and upserts into Qdrant. Deleted document paths are now sent during incremental sync to keep the index clean.
3. **OtterWiki** is included in `sync_rag`, so wiki pages are indexed alongside other homelab docs.
4. **RAG search** is called inline when verified lessons match, keeping the harness state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) informed with relevant context.
5. **Watchdog** components use a 2-stage stall abort with ticket deduplication, max-seq IDs, and secret redaction to prevent runaway processes.

### Port Summary

| Service | Port |
|---------|------|
| Qdrant (vector DB) | `6333` |
| GPT-SoVITS backend | `9880` |

### Key File Paths

- **Server code**: `/opt/raphael-rag/server.py`
- **Model cache**: `/opt/raphael-rag/cache`
- **Voice profile**: `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- **DSP config**: `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant doc chunks from Qdrant, then feed them as context to an LLM for grounded answers. |
| **API** | Application Programming Interface | The HTTP contract (`/health`, `/index`, `/search`) that other Raphael components use to interact with the RAG server. |
| **DB** | Database | Qdrant serves as the vector database storing embedded document chunks. |
| **TTS** | Text-to-Speech | The `tts_adapter_server.py` converts text into Raphael's voice audio via GPT-SoVITS. |
| **DSP** | Digital Signal Processing | The `raphael_dsp.json` config tunes audio output (pitch, normalization, etc.) for the voice sidecar. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`migrate-tier0-to-orin-nano.yml`) provisions the RAG server declaratively. |
| **MD5** | Message Digest 5 | Used to generate deterministic point IDs from `source:path:chunk_index` so re-indexing the same doc overwrites rather than duplicates. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to hash normalized chunk text for deduplication detection. |
| **WAV** | Waveform Audio File Format | The audio format streamed back by the TTS adapter. |
| **Cosine distance** | — | A similarity metric for vectors; values close to 1 mean similar meaning. Qdrant uses this to rank search results. |
| **FastEmbed** | — | A lightweight Python library that

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:01 PM EST.*
