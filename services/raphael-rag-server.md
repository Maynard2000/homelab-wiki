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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same source/path pair to keep the index fresh.
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with their source metadata and text.

### Markdown Chunker (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The chunker is context-aware: it keeps headings attached to their following content and avoids splitting on short fragments. Oversized blocks are split with a sliding window. This ensures no semantic context is lost at chunk boundaries.

### Embedding Pipeline

Each chunk is prefixed with its `[source/path]` tag before embedding, giving the model provenance context. The `BAAI/bge-small-en-v1.5` model (384 dimensions) runs locally via **FastEmbed** — no external API calls. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.

### Qdrant Vector Store

Qdrant runs locally on port **6333**. The collection `homelab_knowledge` uses cosine distance. Each point stores the source, path, chunk index, a normalized content hash (SHA-256, first 16 chars), and the raw chunk text as payload — enabling both retrieval and deduplication.

### TTS Adapter (`tts_adapter_server.py`)

A companion FastAPI service on `orin-nano` that provides text-to-speech via **GPT-SoVITS v2**. It proxies requests to the SoVITS backend (default `127.0.0.1:9880`), manages voice profile loading from `/opt/gpt-sovits/custom_weights/best_voice_profile.json`, and supports streaming WAV output. The default voice profile is `great_sage` with a reference audio clip for voice cloning.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto `orin-nano`, injecting the Qdrant port and RAG root path as Ansible variables. The model cache directory (`/opt/raphael-rag/cache`) is created during provisioning.

### Data Flow

1. **Sync pipelines** (`sync_rag`) collect markdown files from OtterWiki and other documentation sources.
2. Each file is sent as a `DocItem` (source, path, text) to `POST /index`.
3. The server chunks, embeds, and upserts into Qdrant. Deleted document paths are now included in sync payloads so stale vectors are purged.
4. **Raphael's harness** (4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE) calls `POST /search` to retrieve relevant context before generating responses or executing lab actions.
5. Results are returned inline when verified lessons match, keeping the harness loop tight.

### Port Map

| Service | Port |
|---------|------|
| RAG API (FastAPI) | 8000 (default) |
| Qdrant | 6333 |
| GPT-SoVITS backend | 9880 |

### Watchdog & Safety

Recent commits added a **2-stage stall abort** to the watchdog, ticket deduplication with max-sequence IDs, and secret redaction in logs. The `TOOL SAFETY INVARIANT` prompt is synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe tool execution during automated runs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs before generating answers, reducing hallucination |
| **API** | Application Programming Interface | The HTTP contract other services use to query the RAG server |
| **TTS** | Text-to-Speech | The companion adapter converts Raphael's text responses into audio |
| **DB** | Database | Qdrant is the vector database storing embeddings |
| **KV-cache** | Key-Value Cache | In LLM inference, caches attention keys/values; relevant to SoVITS streaming performance |
| **MD5** | Message Digest 5 | Used for deterministic point IDs (not for security — just uniqueness) |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used for content hashing to detect duplicate chunks |
| **NN** | Nearest Neighbor | The search algorithm Qdrant uses to find similar vectors |
| **IaC** | Infrastructure as Code | Ansible playbooks provision the entire RAG stack declaratively |
| **AST** | Abstract Syntax Tree | Referenced in code-trained embedding contexts for structured code indexing |
| **MoE** | Mixture of Experts | Not used here, but relevant to larger embedding/LLM models in the ecosystem |
| **PXE** | Preboot Execution Environment | Not used in this service, but part of the broader homelab boot pipeline |
| **OOM** | Out of Memory | A risk when loading embedding models on edge devices like Orin Nano |
| **TTL** | Time to Live | Relevant to cache expiration policies for model files |
| **Cosine distance** | — | Similarity metric for vectors; 1.0 = identical, 0.0 = orthogonal |
| **FastEmbed** | — | Lightweight Python library for local embedding without GPU dependency |
| **Upsert** | Update + Insert | Idempotent write operation — creates or replaces a point by ID |
| **Sidecar** | — | A service running alongside another (here, alongside the main Raphael harness) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:42 PM EST.*
