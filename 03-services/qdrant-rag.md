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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix string — `"Represent this sentence for searching relevant passages: "` — is prepended to the query text before embedding, following the BGE model's recommended asymmetric retrieval pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

The FastAPI app defines Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus an optional `reset` flag to wipe and rebuild the collection.
- **`SearchReq`** — carries the query string for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted via `redact_text()` before indexing.

Incremental sync is achieved by hashing each document's text (SHA-256, first 16 hex chars) and comparing against a local cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed — or all documents on a `--reset` run — are sent to the `/index` endpoint. Stale entries (files that no longer exist) are also detected and removed.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The sync pipeline targets `{RAG_URL}/index` for document pushes.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct Qdrant port (`{{ qdrant_port }}`) and RAG root path (`{{ rag_root }}`), ensuring the FastAPI app and its cache directory are set up correctly. The playbook `migrate-tier0-to-orin-nano.yml` also contains the raphael-rag server template, reflecting a migration of tier-0 services to the Orin Nano platform.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |

### Operational Flow

1. **Deploy**: Run `deploy-orin-rag.yml` to install raphael-rag and Qdrant on Orin.
2. **Sync**: Execute `sync_rag.py` from lab-runner. It scans repos, hashes documents, and POSTs changed files to `/index`.
3. **Query**: The Raphael assistant sends search queries to `http://agx-orin.home:8002/search`, which performs cosine-similarity lookup against the `homelab_knowledge` collection and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on its training data. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes between sync runs. |
| **Sidecar** | A companion service deployed alongside another service (here, alongside the LLM inference stack) to provide supplementary functionality. |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings with metadata filtering. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **OtterWiki** | A lightweight wiki engine used in the homelab for documentation, running on the Orin Nano. |
| **Pydantic** | A Python data validation library using type hints, used to define request/response models in FastAPI. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:01 AM EST.*
