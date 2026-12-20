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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and a `reset` boolean flag. When `reset` is true, the collection is cleared before indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | SSH to wiki host | `*.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing to strip secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Files that existed in the previous hash cache but no longer exist on disk are removed from the Qdrant collection.
- **Reset mode**: Passing `reset=True` clears the collection and re-indexes everything from scratch.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP (FastAPI) |

Qdrant binds to localhost only—no external access. raphael-rag is reachable on the network at port 8002 so that lab-runner can push documents and the Raphael assistant can query for semantic search.

### Deployment Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles initial deployment to the Orin host. It sets up the raphael-rag application directory, installs dependencies, and configures the service. The playbook **`migrate-tier0-to-orin-nano.yml`** contains the same application template with parameterized paths (`{{ rag_root }}`) and a configurable Qdrant port (`{{ qdrant_port }}`), used during infrastructure migrations.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py` (manually or on schedule).
2. The script collects `.md`/`.yaml`/`.py` files from `homelab-iac` and `lab-runner` repos, plus `.md` files from OtterWiki via SSH.
3. Documents are hashed and diffed against the local cache.
4. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
5. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
6. When Raphael needs context, it POSTs a query to `/search`, receives semantically relevant document chunks, and includes them in the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range 0–2; lower means more similar. Preferred for normalized text embeddings. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding + search for the assistant). |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing short digests of document content. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Embedding** | A fixed-length numerical vector representation of

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:04 AM EST.*
