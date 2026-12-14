# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼──────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at module load time, making the service self-healing on restart.

### API Endpoints & Data Models

raphael-rag exposes a FastAPI app (title: *"Raphael RAG Sidecar"*) with Pydantic request models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — a search query payload.

The `/index` endpoint accepts batches of documents, embeds them, and upserts them into Qdrant. The `reset` flag allows a full re-index by clearing existing points first.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Key sync behaviours:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All document text passes through `redact_text()` before indexing, stripping secrets.
- **Incremental hashing:** SHA-256 digests (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed (or that are new) are sent to the `/index` endpoint.
- **Deletion tracking:** Stale keys (files removed from repos) are detected and deleted from the Qdrant index.
- **Wiki collection:** OtterWiki documents are fetched via SSH from `/opt/otterwiki/app-data/repository`, collecting all `.md` files recursively.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` defaults to `agx-orin.home`. This is the URL that `sync_rag.py` targets when pushing documents.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook, which provisions both Qdrant and raphael-rag on the Orin host. The playbook templates the server code with the correct Qdrant port via `{{ qdrant_port }}` and sets the rag root path via `{{ rag_root }}`.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook exists for migrating tier-0 services, and contains a copy of the raphael-rag server template, indicating the service was considered for placement on the Orin Nano at some point but currently lives on the full Orin.

### Operational Flow

1. **Deploy:** Run `deploy-orin-rag.yml` to start Qdrant and raphael-rag on Orin.
2. **Index:** Run `sync_rag.py` from lab-runner to populate the index.
3. **Query:** Raphael's tool layer calls the `/search` endpoint on raphael-rag to retrieve relevant passages, which are then injected into LLM prompts.
4. **Update:** Re-run `sync_rag.py` periodically; only changed files are re-embedded and upserted.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without needing a GPU server. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more similar. |
| **Sidecar** | A companion service that runs alongside another service (here, alongside the Raphael assistant) to provide a specific capability. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |
| **Upsert** | A database operation that inserts a new record or updates an existing one, depending on whether the key already exists. |
| **Pydantic** | A Python data validation library. Used to define and validate request/response models in FastAPI. |
| **SSH** | Secure Shell — a protocol for remote command execution. Used to fetch OtterWiki documents from a remote host. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:57 AM EST.*
