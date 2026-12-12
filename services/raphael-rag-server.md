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
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection. On non-reset upserts, it first deletes stale points for the same source/path pair.
- **`POST /search`** — Accepts a query string and a `limit` (default 5). Prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds the query, and performs a nearest-neighbor search in Qdrant. Returns matching chunks with their source metadata.

### Markdown Chunker (`chunk_markdown`)

Documents are split into ~900-character chunks with 140-character overlap. The chunker is context-aware: it keeps headings attached to their following content and avoids splitting on short fragments. Oversized blocks are split with a sliding window.

### Embedding Pipeline

Each chunk is prefixed with `[source/path]` metadata before embedding, giving the model structural context. The `BAAI/bge-small-en-v1.5` model produces 384-dimensional vectors. A SHA-256 hash of the normalized chunk text is stored as a `hash` field for deduplication.

### Qdrant Vector Store

Qdrant runs locally on port `6333`. The collection `homelab_knowledge` uses cosine distance. Point IDs are deterministic MD5 hashes of `source:path:chunk_index`, making upserts idempotent.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `migrate-tier0-to-orin-nano.yml` templates `server.py` onto `orin-nano`, substituting the Qdrant port and RAG root path at deploy time. The model cache lives at `/opt/raphael-rag/cache` (templated as `{{ rag_root }}/cache`).

### Data Flow

1. **Sync pipeline** (`sync_rag`) reads wiki pages and document paths, then POSTs batches to `/index`.
2. **Incremental sync** now sends deleted document paths so stale vectors are purged.
3. **OtterWiki** is included in the sync scope alongside other knowledge sources.
4. **Raphael's tool harness** calls `/search` during the VALIDATE phase of its 4-phase state machine to retrieve relevant context before executing actions.

### Port & Network Summary

| Service | Endpoint |
|---------|----------|
| RAG Server | `orin-nano:8000` (FastAPI) |
| Qdrant | `localhost:6333` (same node) |

---

## 4. Recent Changes (from Commits)

- **`f29edaa`** — TOOL SAFETY INVARIANT synced with `harness_policy.MUTATING_TOOLS`
- **`dac8ccd`** — 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction in watchdog
- **`3b90bcc`** — Harness refactored to 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **`dfe0085`** — Deleted document paths sent during incremental `sync_rag`
- **`aafa184`** — OtterWiki included in `sync_rag` and Qdrant sync on every commit
- **`c3af6f0`** — `rag_search` kept inline when verified lessons match

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs, then feed them to an LLM for grounded answers. This server is the "R" in RAG. |
| **API** | Application Programming Interface | The HTTP contract (`/health`, `/index`, `/search`) that other services call. |
| **DB** | Database | Qdrant is a specialized database for vector similarity search. |
| **KV-cache** | Key-Value Cache | Not used directly here, but relevant to LLM inference on the same node — cached attention keys speed up generation. |
| **MD5** | Message Digest 5 | Used to generate deterministic point IDs so upserts are idempotent (same doc → same ID → no duplicates). |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to hash chunk text for deduplication detection. |
| **IaC** | Infrastructure as Code | The Ansible playbook that deploys this service is IaC — no manual SSH setup needed. |
| **AST** | Abstract Syntax Tree | Referenced in past threads for code-aware chunking (embedding code structure rather than raw text). |
| **TTL** | Time To Live | Not currently used in Qdrant points, but a concept relevant for cache invalidation in sync pipelines. |
| **OOM** | Out of Memory | A risk when embedding large batches; the chunker's size limit (900 chars) helps prevent memory spikes. |
| **Cosine Distance** | — | A similarity metric where 0 = identical direction. Qdrant uses it to rank chunks by semantic relevance. |
| **FastEmbed** | — | A lightweight Python library that runs embedding models locally without needing a GPU server or API call. |
| **Sidecar** | — | An architectural pattern where a helper service runs alongside the main application, providing a single capability (here: semantic search). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:25 AM EST.*
