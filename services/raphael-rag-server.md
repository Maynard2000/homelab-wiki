# Raphael RAG Server — Service Deep-Dive

## Overview

The **Raphael RAG Server** is a FastAPI-based retrieval-augmented generation sidecar running on the **Orin Nano** node. It provides semantic search over homelab documentation by embedding text chunks into vectors and querying them via a local Qdrant instance. The service is designed to be consumed by other Raphael components (wiki planner, lab-runner tools) that need context-aware answers from indexed knowledge bases.

---

## 1. What Is Installed & Configured

| Component | Detail |
|-----------|--------|
| **Framework** | FastAPI (Python) |
| **Embedding Model** | `BAAI/bge-small-en-v1.5` via FastEmbed |
| **Vector DB** | Qdrant (localhost, port `6333`) |
| **Collection** | `homelab_knowledge` — 384-dim vectors, cosine distance |
| **Model Cache** | `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH` env var) |
| **Deployment** | Ansible playbook: `deploy-orin-rag.yml` |
| **Node** | Orin Nano |
| **App Title** | `Raphael RAG Sidecar (Orin Nano)` |

---

## 2. What Each Component Does (Plain English)

### FastAPI Application (`server.py`)

The app exposes three HTTP endpoints:

- **`GET /health`** — Returns status, node name (`orin-nano`), model identifier, and the current point count in Qdrant. Useful for monitoring and uptime checks.
- **`POST /index`** — Accepts a batch of documents (each with `source`, `path`, `text`), chunks them, embeds each chunk, and upserts into Qdrant. Supports a `reset` flag to wipe and rebuild the entire collection.
- **`POST /search`** — Accepts a query string and limit (default 5), embeds the query with the BGE prefix, queries Qdrant for the nearest vectors, deduplicates results by content hash, and returns ranked passages with scores.

### Embedding Pipeline

The `BAAI/bge-small-en-v1.5` model produces **384-dimensional vectors**. At index time, each chunk is prefixed with its source/path for context (e.g., `[homelab-iac/server.py]\n<chunk text>`). At query time, the BGE query prefix is prepended:

```
"Represent this sentence for searching relevant passages: "
```

This prefix is a requirement of the BGE model family to improve retrieval quality — without it, query-to-document similarity scores degrade significantly.

### Markdown Chunking (`chunk_markdown`)

Documents are split intelligently rather than naively by character count:

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the following block so they never become orphaned.
- **Size-bounded packing**: Blocks are greedily packed into chunks up to **900 characters** with a **140-character overlap** between consecutive chunks.
- **Oversized block splitting**: If a single block exceeds the chunk size, it is split with a sliding window (`step = size - overlap`).

### Deduplication at Search Time

The `/search` endpoint queries Qdrant for `limit * 2` raw hits, then deduplicates by a 16-character SHA-256 hash of each chunk's text. This prevents near-duplicate passages (e.g., from overlapping chunks) from crowding the result set.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is available locally. The collection is auto-created at startup via `ensure_collection()` — if `homelab_knowledge` does not exist in Qdrant, it is created with 384-dim cosine-distance vectors.

### Port & Network Topology

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG Server** | `8002` | FastAPI sidecar (inferred from wiki planner config) |
| **Qdrant** | `6333` | Local vector database on the same node |

The RAG server connects to Qdrant via `http://localhost:6333` — no external network calls. The wiki planner's RAG query string (`"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`) confirms port 8002 as the service port.

### Data Flow

```
Document Source (Git repo files)
        │
        ▼
  POST /index  ──►  chunk_markdown()  ──►  FastEmbed (BGE)  ──►  Qdrant upsert
        │                                                              │
        │         ┌──────────────────────────────────────────────────┘
        ▼         ▼
  POST /search  ──►  embed query  ──►  Qdrant query_points  ──►  deduplicate  ──►  ranked results
```

1. **Indexing**: A caller (e.g., `sync_rag.py` in lab-runner) sends documents via `POST /index`. Each document is chunked, embedded, and upserted into Qdrant with a deterministic MD5-based point ID (`source:path:chunk_index`). Before upserting, old points for the same `source`/`path` pair are deleted via a Qdrant filter to avoid stale duplicates.
2. **Searching**: A caller sends a natural-language query via `POST /search`. The query is embedded with the BGE prefix, Qdrant returns the nearest vectors, and results are deduplicated and ranked by cosine similarity score.

### Integration with Wiki Planner

The `_wiki_planner.py` in lab-runner references the RAG service with the slug `services/rag.md` and watches for changes in `sync_rag.py`, `rag`, and `qdrant` keywords. The planner uses the RAG server to retrieve relevant documentation context when generating or updating wiki pages — making the RAG server the semantic-search backbone for automated documentation.

### Key Files

| File | Purpose |
|------|---------|
| `homelab-iac/files/raphael-rag/server.py` | Main application source |
| `homelab-iac/playbooks/deploy-orin-rag.yml` | Ansible deployment playbook |
| `lab-runner/tools/sync_rag.py` | Client that pushes documents to the RAG index |
| `lab-runner/tools/_wiki_planner.py` | Wiki automation that queries the RAG server |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:07 AM EST.*
