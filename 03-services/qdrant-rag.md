# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the BGE convention for asymmetric retrieval.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at startup and creates the collection if it doesn't already exist.

### API Models (Pydantic)

The FastAPI app defines these request schemas:

- **`DocItem`** — `source` (str), `path` (str), `text` (str)
- **`IndexReq`** — `docs: List[DocItem]`, `reset: bool = False`
- **`SearchReq`** — query text and optional filters

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method | Filter |
|---|---|---|
| `homelab-iac` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local filesystem walk | Same extensions |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` | `*.md` only |

Skipped directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. The file `inventory.json` and `static/sw.js` are also excluded.

### Incremental Sync & Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but absent from the current scan) are tracked in a `deleted_items` list and removed from the Qdrant collection. A `reset=True` flag forces a full re-index.

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials are stripped.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI app to the Orin node. Sets up the application directory, installs dependencies, and ensures the service is running.
- **`migrate-tier0-to-orin-nano.yml`** — Contains a migration path that templates the raphael-rag server code with configurable `qdrant_port` and `rag_root` variables, allowing the RAG stack to be relocated between nodes.

### Sync Execution

The sync is triggered from the lab-runner toolchain. The `sync_rag.py` module exposes a `run(reset=False)` function that:

1. Collects documents from all three sources
2. Compares SHA-256 digests against the local hash cache
3. POSTs changed/new documents to `{RAG_URL}/index`
4. Removes stale entries from the Qdrant collection
5. Writes the updated hash cache to disk

The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

### Dependencies

- **Python**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant server running on localhost:6333
- **SSH access**: lab-runner must have SSH connectivity to `WIKI_HOST` for OtterWiki document collection

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **Qdrant** | An open-source vector database optimized for similarity search. Stores high-dimensional embeddings and returns the nearest matches. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes efficiently. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range 0–2; lower means more similar. |
| **Sidecar** | A helper service that runs alongside a main application, providing supplementary functionality (here, semantic search for the assistant). |
| **Embedding** | A fixed-length numerical vector representing the semantic meaning

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:21 PM EST.*
