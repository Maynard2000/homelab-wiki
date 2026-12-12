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
- **`POST /search`** — Accepts a query string and a `limit` (default 5), prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with source metadata.

### Chunking Logic (`chunk_markdown`)

Documents are split on double-newlines into blocks. Short blocks (< 90 chars) and headings are merged with the following block to preserve context. Blocks are then packed into ~900-character chunks with a 140-character overlap to avoid losing meaning at boundaries. Oversized blocks are split with the same overlap stride.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` tag before embedding, giving the model provenance context. The `BAAI/bge-small-en-v1.5` model (384 dimensions) runs locally via **FastEmbed** — no external API calls. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.

### Qdrant Vector Database

Qdrant runs locally on `orin-nano` at port **6333**. The single collection `homelab_knowledge` uses cosine distance over 384-dimensional vectors. Each point stores the source, path, chunk index, a normalized SHA-256 hash (for dedup detection), and the raw chunk text.

### TTS Adapter Sidecar (`tts_adapter_server.py`)

A companion FastAPI service on `orin-nano` that proxies speech synthesis to a **GPT-SoVITS** backend (port **9880**). It:

- Loads a voice profile from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`
- Syncs GPT and SoVITS weights to the backend on weight changes
- Normalizes "Sage cadence" text (adjusts punctuation for the Great Sage voice persona)
- Streams WAV audio back via `/v1/audio/speech`
- Exposes its own `/health` endpoint with engine, voice, and weight status

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is provisioned via the Ansible playbook **`migrate-tier0-to-orin-nano.yml`**, which templates `server.py` with the correct `rag_root` and `qdrant_port` variables, writes it to disk, and ensures the FastEmbed cache directory exists at `/opt/raphael-rag/cache`.

### Data Flow

1. **Sync pipelines** (e.g., `sync_rag`) collect markdown files from OtterWiki and other sources, then POST them to `/index`.
2. Deleted document paths are now sent during incremental sync so stale vectors are purged.
3. **Raphael's harness** (4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE) calls `/search` to retrieve relevant context before generating responses.
4. The **watchdog** system (with 2-stage stall abort and ticket dedup) monitors service health via `/health`.

### Port Summary

| Service | Port |
|---------|------|
| RAG Server (FastAPI) | 8000 (default) |
| Qdrant | 6333 |
| GPT-SoVITS Backend | 9880 |
| TTS Adapter | 8001 (default) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs, then feed them to an LLM for grounded answers |
| **API** | Application Programming Interface | The HTTP contract other services use to query/index knowledge |
| **DB** | Database | Qdrant acts as the vector database storing embeddings |
| **TTS** | Text-to-Speech | The adapter converts Raphael's text responses into spoken audio |
| **KV-cache** | Key-Value Cache | In LLM inference, caches attention keys/values for faster generation; relevant to the GPT-SoVITS backend's performance |
| **MD5** | Message Digest 5 | Used for deterministic point IDs (not for security—just uniqueness) |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used for normalized chunk hashing to detect content changes |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys this service is part of the homelab's IaC |
| **AST** | Abstract Syntax Tree | Referenced in code-trained embedding contexts for code-aware RAG |
| **MoE** | Mixture of Experts | An LLM architecture pattern; not directly used here but relevant to model selection discussions |
| **OOM** | Out of Memory | A risk when embedding large batches; chunking keeps memory bounded |
| **TTL** | Time to Live | Not set on Qdrant points here, but relevant for cache invalidation strategies |
| **Cosine Distance** | Cosine similarity metric | Measures angular difference between vectors; standard for text embeddings |
| **FastEmbed** | Lightweight embedding library | Runs BGE models locally without heavy dependencies like PyTorch |
| **GPT-SoVITS** | GPT + SoftVC VITS | A voice cloning/synthesis model used for Raphael's "Great Sage" voice |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:40 AM EST.*
