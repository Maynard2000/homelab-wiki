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

- **Block-aware merging**: Headings (lines starting with `#`), horizontal rules (`---`), and short blocks (< 90 chars) are merged with the next block to preserve context.
- **Size-bounded packing**: Blocks are accumulated into chunks up to **900 characters** with a **140-character overlap** between consecutive chunks.
- **Oversized block splitting**: If a single block exceeds the chunk size, it is split using a sliding window (`step = size - overlap`).

### Deduplication at Search Time

The `/search` endpoint retrieves `limit * 2` raw hits from Qdrant, then deduplicates by a **16-character SHA-256 hash** of each chunk's text. This prevents near-duplicate passages from crowding the result set.

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` provisions the service on the Orin Nano. It writes the `server.py` application file, sets the `FASTEMBED_CACHE_PATH` environment variable to `/opt/raphael-rag/cache`, and ensures the FastEmbed model is cached locally so the service can start without downloading weights at runtime.

### Port & Network Topology

| Service | Port | Role |
|---------|------|------|
| **Raphael RAG Server** | `8002` | FastAPI sidecar (inferred from wiki planner config) |
| **Qdrant** | `6333` | Local vector database (localhost only) |

The RAG server connects to Qdrant via `http://localhost:6333` — both services co-reside on the Orin Nano. No external network exposure is required for the vector store.

### Data Flow: Indexing

```
Client → POST /index {docs: [{source, path, text}], reset: false}
  → chunk_markdown(text) splits into ≤900-char chunks
  → Each chunk prefixed with [source/path]
  → FastEmbed generates 384-dim vector
  → PointStruct built with MD5-based ID, vector, and payload (source, path, chunk index, hash, text)
  → Qdrant upsert (or delete-then-upsert per document)
```

When `reset: true`, the entire collection is deleted and recreated before indexing.

### Data Flow: Searching

```
Client → POST /search {query: "...", limit: 5}
  → BGE query prefix prepended to query string
  → FastEmbed embeds the prefixed query → 384-dim vector
  → Qdrant query_points returns top (limit*2) nearest vectors
  → Results deduplicated by content hash
  → Top `limit` unique results returned with scores, source, path, text
```

### Integration with Lab-Runner

The wiki planner (`_wiki_planner.py`) references the RAG service with the query string `"qdrant raphael-rag port 8002 6333 FastEmbed indexing search chunks"`, confirming the service listens on **port 8002**. The planner also tracks `sync_rag.py` as a companion tool responsible for pushing updated documentation into the RAG index, ensuring the knowledge base stays current as the homelab evolves.

### Startup Sequence

1. `FASTEMBED_CACHE_PATH` is set to `/opt/raphael-rag/cache`.
2. `TextEmbedding(model_name="BAAI/bge-small-en-v1.5")` initializes the embedder (loads from cache).
3. `QdrantClient(url="http://localhost:6333")` connects to the local Qdrant instance.
4. `ensure_collection()` runs at module load — if `homelab_knowledge` does not exist, it is created with 384-dim cosine-distance vectors.
5. FastAPI begins serving requests.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:25 AM EST.*
