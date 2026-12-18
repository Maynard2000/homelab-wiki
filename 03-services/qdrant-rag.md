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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy (the BGE asymmetric retrieval pattern).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the collection if it doesn't already exist:

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. It embeds each document and upserts the vectors into Qdrant.
- **`POST /search`** — accepts a query, embeds it with the BGE query prefix, and returns the top-k most similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and performs incremental indexing:

1. **Collects documents** from three sources:
   - `homelab-iac` repo (`~/homelab-iac`)
   - `lab-runner` repo (`~/lab-runner`)
   - OtterWiki pages (fetched via SSH from `WIKI_HOST`, reading `/opt/otterwiki/app-data/repository`)
2. **Filters** to allowed extensions: `.md`, `.yaml`, `.yml`, `.py`. Skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.
3. **Hashes** each document's text (SHA-256, first 16 hex chars) and compares against a local cache at `~/.cache/raphael_rag_hashes.json`.
4. **Pushes** only new or changed documents to `RAG_URL/index`. Detects deleted files and removes stale vectors.
5. **Redacts** sensitive content via `redact_text()` before indexing.

A `reset` flag forces a full re-index, clearing the collection first.

## Deployment & Wiring

### Ports & URLs

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` defaults to `http://agx-orin.home:8002` in `config.py`. The Qdrant client inside raphael-rag connects to `http://localhost:6333` (or `http://localhost:{{ qdrant_port }}` in the Ansible template).

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI app to the Orin host. It templates the server code, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.
- **`migrate-tier0-to-orin-nano.yml`** — includes raphael-rag migration steps, templating the same server structure with the BGE model and Qdrant client configuration.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |

### Dependencies

- **Python**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant vector database (running on port 6333)
- **SSH access** from lab-runner to `WIKI_HOST` for OtterWiki document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint. Used here to detect file changes efficiently. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:58 PM EST.*
