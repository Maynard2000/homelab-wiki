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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality — a best practice for BGE models. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, `ensure_collection()` checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. It embeds each document and upserts the vectors into Qdrant.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k semantically similar chunks from Qdrant.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All document text passes through `redact_text()` before indexing, stripping secrets.
- **Incremental hashing:** SHA-256 digests (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed.
- **Deletion detection:** Files removed from source repos are identified and their vectors deleted from Qdrant.
- **Reset mode:** Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

### Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin host identifier |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed on the network. raphael-rag is reachable on the LAN at port 8002 for sync operations from lab-runner.

### Ansible Playbooks

The deployment playbook `deploy-orin-rag.yml` handles initial setup on Orin. A migration playbook `migrate-tier0-to-orin-nano.yml` also contains raphael-rag configuration, templating the Qdrant port via `{{ qdrant_port }}` and the RAG root via `{{ rag_root }}`.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py` (manually or on schedule).
2. Documents are collected, redacted, and hashed.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each chunk using `fastembed` (BAAI/bge-small-en-v1.5).
5. Vectors are upserted into Qdrant's `homelab_knowledge` collection.
6. At query time, the Raphael assistant calls `/search` with a natural-language question.
7. Top-k results are injected into the LLM prompt as context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to ground responses in factual data. |
| **Qdrant** | An open-source vector database optimized for similarity search on high-dimensional embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **fastembed** | A lightweight Python library by Qdrant for generating text embeddings locally without heavy dependencies. |
| **BAAI/bge-small-en-v1.5** | A compact embedding model from the Beijing Academy of AI that maps text to 384-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **SHA-256** | A cryptographic hash function used here to detect file changes efficiently. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Top-k** | The number of most-similar results returned from a vector search. |
| **OtterWiki** | A lightweight Markdown-based wiki used in the homelab for documentation. |
| **lab-runner** | The homelab node responsible for executing automation scripts and sync pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:57 AM EST.*
