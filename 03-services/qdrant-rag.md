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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

The FastAPI app defines three Pydantic models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean (defaults to `False`). When `reset` is `True`, the entire collection is wiped before re-indexing.
- **`SearchReq`** — used for semantic search queries against the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and performs incremental indexing:

1. **Document collection** from three sources:
   - `homelab-iac` repo (`~/homelab-iac`)
   - `lab-runner` repo (`~/lab-runner`)
   - OtterWiki pages via SSH to `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`

2. **Filtering**: only `.md`, `.yaml`, `.yml`, and `.py` files are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The files `inventory.json` and `static/sw.js` are explicitly excluded.

3. **Redaction**: all document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

4. **Hash-based diffing**: each document is keyed by `source + path`, hashed with SHA-256 (first 16 hex chars), and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint. Deleted files are detected and removed from the collection.

5. **Reset mode**: passing `reset=True` forces a full re-index of all documents.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| raphael-rag API | `agx-orin.home` | 8002 |
| Qdrant DB | `agx-orin.home` (localhost) | 6333 |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the single configuration point that `sync_rag.py` uses to locate the RAG service.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto Orin, substituting the `qdrant_port` variable and `rag_root` path. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server template, indicating the service was migrated to the Orin Nano tier at some point.

### Key Paths

| Item | Path |
|---|---|
| FastEmbed cache | `/opt/raphael-rag/cache` |
| Hash cache (lab-runner) | `~/.cache/raphael_rag_hashes.json` |
| OtterWiki repo | `/opt/otterwiki/app-data/repository` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **BGE** | BAAI General Embeddings — a family of open-source text embedding models from the Beijing Academy of Artificial Intelligence. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Qdrant** | An open-source vector similarity search database optimized for storing and querying high-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here for change detection (truncated to 16 hex chars). |
| **Sidecar** | A companion service that runs alongside another service to provide supplementary functionality (here, RAG capabilities). |
| **Pydantic** | A Python data validation library using type hints; used to define and validate API request/response models. |
| **Vector embedding** | A numerical representation (array of floats) of text that captures semantic meaning, enabling similarity search. |
| **Incremental indexing** | Only re-processing documents that have changed since the last sync, rather than rebuilding the entire index. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:07 AM EST.*
