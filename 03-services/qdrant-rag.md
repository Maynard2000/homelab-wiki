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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy — a technique recommended by the BGE model family.

The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the collection if it doesn't already exist:

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

### API Data Models

The FastAPI app exposes two primary request schemas:

- **`IndexReq`** — accepts a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the entire index.
- **`SearchReq`** — accepts a query string for semantic search against the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Key behaviours:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** all text passes through `redact_text()` before indexing, stripping secrets
- **Incremental sync:** SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed.
- **Deletion tracking:** stale keys (files removed from source) are detected and deleted from the Qdrant collection.
- **Reset mode:** passing `reset=True` clears the hash cache and re-indexes everything.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the `server.py` with the correct `qdrant_port` variable and `rag_root` path.

### File Layout on Orin

```
/opt/raphael-rag/
├── server.py          # FastAPI application
├── cache/             # fastembed model cache
└── ...
```

### Sync Invocation

The sync tool is invoked as a tool call from the Raphael assistant. The `run()` function in `sync_rag.py` accepts a `reset` boolean and returns a status string. It POSTs to `{RAG_URL}/index` with the batch of changed documents.

### Network Flow

1. **lab-runner** executes `sync_rag.py`
2. Script collects docs from local repos and SSH-fetches OtterWiki markdown
3. Changed docs are POSTed to `http://agx-orin.home:8002/index`
4. raphael-rag embeds each document using BGE-small-en-v1.5
5. Vectors are upserted into Qdrant at `localhost:6333`
6. Raphael queries `http://agx-orin.home:8002/search` for semantic retrieval during conversations

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving factual accuracy. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more semantically similar. |
| **BGE** | BAAI General Embeddings — a family of open-source embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the RAG sidecar. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes between sync runs. |
| **Fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies like PyTorch. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **Qdrant** |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:22 AM EST.*
