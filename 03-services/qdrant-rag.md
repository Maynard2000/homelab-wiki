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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the collection `homelab_knowledge` if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes key endpoints consumed by the sync pipeline and the assistant:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k most similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and performs incremental indexing:

1. **Collect** — gathers documents from three sources:
   - `homelab-iac` repo (`~/homelab-iac`)
   - `lab-runner` repo (`~/lab-runner`)
   - OtterWiki (`wiki.home`) via SSH, reading `/opt/otterwiki/app-data/repository`
2. **Filter** — only `.md`, `.yaml`, `.yml`, and `.py` files are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped.
3. **Hash** — each document's text is SHA-256 hashed (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes.
4. **Diff & Push** — only documents whose hash changed (or all, if `reset=True`) are sent to `POST /index`. Deleted files are detected by comparing old vs. new hash keys and removed from the collection.
5. **Redact** — all text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002.

### Environment Variables

Key configuration in `config.py`:

- `ORIN_HOST` — defaults to `agx-orin.home`
- `RAG_URL` — defaults to `http://{ORIN_HOST}:8002`
- `WIKI_HOST` — defaults to `ORIN_NANO_HOST` (used by sync to SSH for wiki docs)

### Ansible Playbooks

Deployment is handled by `deploy-orin-rag.yml` in the `homelab-iac` playbooks directory. This playbook templates the `server.py` file onto the Orin host, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache root via `{{ rag_root }}`. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server template for tier-0 migration scenarios.

### Dependencies

The raphael-rag server requires:

- **FastAPI** + **Uvicorn** — web framework
- **fastembed** — lightweight embedding library (ONNX-based, no PyTorch needed)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response models

The sync pipeline on lab-runner uses only stdlib (`hashlib`, `urllib.request`, `json`, `pathlib`) plus the shared `_exec` module for SSH and redaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and finds the nearest neighbors to a query vector. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **FastAPI** | A modern Python web framework for building APIs, with automatic validation via Pydantic and async support. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range 0–2; lower means more similar. Preferred for normalized embeddings. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning so that similar texts produce nearby vectors. |
| **Sidecar** | A companion service running alongside another service on the same host, providing auxiliary functionality (here, embedding + search for the assistant). |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists (insert + update combined). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes efficiently without comparing full content. |
| **OtterWiki** | A lightweight, Markdown-based wiki engine used in the homelab for documentation. Its git-backed repository

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:22 AM EST.*
