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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same `source`/`path` pair so re-indexed documents don't accumulate duplicates.
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix (`"Represent this sentence for searching relevant passages: "`), queries Qdrant for the nearest vectors, and returns ranked results with source metadata and text snippets.

### Chunking Strategy (`chunk_markdown`)

Documents are split on double-newlines into blocks. Short blocks (< 90 chars), headings, and horizontal rules are merged with the next block to preserve context. Blocks are then packed into **900-character chunks** with **140-character overlap** so that sentences spanning chunk boundaries aren't lost. Oversized blocks are split with a sliding window.

### Point Identity & Deduplication

Each chunk gets a deterministic MD5-based point ID derived from `source:path:chunk_index`. A normalized SHA-256 hash (whitespace-collapsed, first 16 hex chars) is stored in the payload for content-change detection. Before upserting, `_delete_doc_points` removes all existing points matching the same `source` and `path` filter, preventing stale duplicates.

### Embedding Model

The `BAAI/bge-small-en-v1.5` model produces **384-dimensional** dense vectors. It runs locally via FastEmbed with the model cache at `/opt/raphael-rag/cache`. Query-side embeddings are prefixed with the BGE retrieval instruction string to improve search quality.

### Qdrant Vector Database

Qdrant runs locally on `localhost:6333`. The collection `homelab_knowledge` is created on startup if it doesn't exist, configured with cosine distance. All vector operations (upsert, delete, search) go through the `qdrant_client` Python SDK.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The service is deployed through the playbook `migrate-tier0-to-orin-nano.yml`, which templates `server.py` with the correct `rag_root` and `qdrant_port` variables, writes it to the Orin Nano, and ensures the FastEmbed cache directory exists.

### Sync Pipeline Integration

The `sync_rag` pipeline (triggered on every commit) now includes **OtterWiki** documents and sends **deleted document paths** so the RAG index stays in sync with the wiki. This means:

- New/updated pages are chunked, embedded, and upserted.
- Deleted pages have their vectors explicitly removed.
- The collection reflects the current state of all indexed knowledge bases.

### Data Flow

1. **Sync trigger** → Git commit fires `sync_rag`
2. **Document collection** → Markdown files gathered (wiki, OtterWiki, lessons)
3. **Chunking** → `chunk_markdown()` splits into 900-char overlapping segments
4. **Embedding** → FastEmbed produces 384-dim vectors per chunk
5. **Upsert** → Vectors + payload sent to Qdrant via `POST /index`
6. **Query** → Raphael tools call `POST /search` with a natural-language question
7. **Results** → Ranked text chunks returned for LLM context injection

### Port & Network Summary

| Service | Endpoint |
|---------|----------|
| RAG Server | `orin-nano` : (FastAPI default) |
| Qdrant | `localhost:6333` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs, inject into LLM prompt for grounded answers |
| **API** | Application Programming Interface | The HTTP contract other services use to index/search |
| **DB** | Database | Qdrant is the vector database storing embeddings |
| **KV-cache** | Key-Value Cache | Not used here, but relevant to LLM inference on Orin Nano |
| **MD5** | Message Digest 5 | Used for deterministic point IDs in Qdrant |
| **SHA** | Secure Hash Algorithm | SHA-256 used for content-change detection hashes |
| **SDK** | Software Development Kit | The `qdrant_client` Python library |
| **IaC** | Infrastructure as Code | Ansible playbooks deploy and configure this service |
| **TLA** | Three-Letter Acronym | This section's naming convention |
| **Cosine** | Cosine Similarity | Distance metric for comparing embedding vectors |
| **FastEmbed** | Fast Embedding Library | Lightweight Python library running BGE models locally |
| **BGE** | BAAI General Embedding | The specific embedding model family used |
| **TTS** | Text-to-Speech | Separate service on Orin Nano (GPT-SoVITS adapter) |
| **DSP** | Digital Signal Processing | Applied to TTS output via `raphael_dsp.json` |
| **OOM** | Out of Memory | Risk when embedding large batches on edge hardware |
| **TTL** | Time to Live | Not explicitly used, but relevant for cache invalidation |
| **AST** | Abstract Syntax Tree | Not used here; relevant to code-analysis tools elsewhere in the lab |
| **MoE** | Mixture of Experts | Not used here; relevant to LLM architecture choices |
| **STT** | Speech-to-Text | Complementary to TTS in the multimodal pipeline |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:38 AM EST.*
