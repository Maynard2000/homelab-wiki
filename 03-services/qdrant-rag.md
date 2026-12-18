# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌──────────────────────────────────────────────────┐
│  Orin (agx-orin.home)                           │
│                                                  │
│  ┌───────────────┐      ┌────────────────┐       │
│  │  raphael-rag  │─────▶│  Qdrant DB     │       │
│  │  :8002        │      │  :6333         │       │
│  └───────┬───────┘      └────────────────┘       │
│          │                                       │
└──────────┼──────────────────────────────────────┘
           │  HTTP (POST /index, /search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended to the query string:

> `Represent this sentence for searching relevant passages: `

This prefix is required by the BGE model family to produce optimal query embeddings.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection if it doesn't already exist.

### API Endpoints & Request Models

raphael-rag exposes a FastAPI app titled *"Raphael RAG Sidecar (Orin Nano)"* with these key request schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — a search query payload.

The `/index` endpoint accepts `IndexReq`. When `reset` is `True`, the existing collection is wiped before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

**File filtering rules:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Skipped files:** `inventory.json`, `static/sw.js`

All collected text is passed through `redact_text()` before indexing to strip secrets.

**Incremental sync:** A SHA-256 hash cache is stored at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hash keys against current ones and removed from the Qdrant collection. A `reset=True` flag forces a full re-index.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the server code with the correct `qdrant_port` variable and `rag_root` path.

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting `.md`, `.yaml`, `.yml`, and `.py` files from homelab-iac, lab-runner, and OtterWiki.
2. Files are hashed and compared against the local cache. Only changed/new files are sent.
3. Documents are POSTed to `http://agx-orin.home:8002/index` as a JSON payload of `DocItem` objects.
4. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts the vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with the BGE prefix), searches Qdrant via cosine similarity, and returns matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity search. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar. |
| **bge-small-en-v1.5** | A compact English embedding model from BAAI that produces 384-dimensional vectors, chosen for its efficiency on edge hardware. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:12 AM EST.*
