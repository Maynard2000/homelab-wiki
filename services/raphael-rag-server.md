# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is designed to be consumed by other Raphael components (wiki planner, lab-runner tools) that need context-aware answers from indexed knowledge bases.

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
| **Deployment** | Ansible: `deploy-orin-rag.yml` |

---

## 2. What Each Component Does (Plain English)

### FastAPI Application (`server.py`)

The app exposes three HTTP endpoints:

- **`GET /health`** — Returns status, node name (`orin-nano`), model identifier, and the current point count in Qdrant. Useful for monitoring and uptime checks.
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection.
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix (`"Represent this sentence for searching relevant passages: "`), queries Qdrant for the nearest vectors, and returns ranked passages with scores, source, and path.

### Embedding Pipeline

The `BAAI/bge-small-en-v1.5` model runs locally via the **FastEmbed** library—no GPU inference server required. It produces 384-dimensional vectors. The model cache is pinned to `/opt/raphael-rag/cache` so weights persist across restarts and Ansible re-deploys.

### Chunking Strategy

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It intelligently preserves Markdown structure by keeping headings attached to their following content blocks and merging short fragments. Oversized blocks are split with a sliding window.

### Document Deduplication

Before upserting, the server deletes any existing points matching the same `source` + `path` pair (unless `reset` mode is active). Each chunk gets a deterministic MD5-based point ID derived from `source:path:chunk_index`, and a SHA-256 content hash for change detection.

---

## 3. How It Is Deployed & Wired Together

### Deployment

The service is provisioned via the Ansible playbook **`deploy-orin-rag.yml`** in the `homelab-iac` repository. The playbook writes `server.py` to disk, configures a **systemd unit** for the FastAPI process, and ensures the Qdrant instance is reachable at `localhost:6333`.

### Data Flow

1. **Indexing:** A caller (e.g., wiki planner or `wiki_write` hook) POSTs documents to `/index`. The server chunks, embeds, and upserts into Qdrant.
2. **Retrieval:** Raphael's orchestrator or tools POST a query to `/search`. The server embeds the query and returns the top-K semantically similar passages.
3. **Health:** Monitoring or startup checks hit `/health` to confirm the service is up and report the indexed point count.

### Key Ports & Paths

- **FastAPI app:** served via systemd (port assigned by uvicorn config in the playbook)
- **Qdrant:** `http://localhost:6333` (same-node, no external DB daemon)
- **Model cache:** `/opt/raphael-rag/cache`

### Relationship to Other Nodes

Per the semantic vector RAG upgrade plan, embedding services may also run on **`z170n`** (`192.168.1.103`) alongside the primary LLM, and vector storage was planned for **`sandbox`** (`192.168.1.99`) using sqlite-vec. However, the **canonical deployed configuration** runs entirely on the Orin Nano with a local Qdrant instance—keeping the RAG sidecar self-contained and stateless from the orchestrator's perspective.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:14 AM EST.*
