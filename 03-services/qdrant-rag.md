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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a `SearchReq` body and returns semantically matched documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location |
|---|---|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets.

Incremental sync works by maintaining a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current file set, and stale entries are removed from the Qdrant collection. A `--reset` flag forces a full re-index.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | Host running OtterWiki |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network.

### Ansible Playbooks

Deployment is managed through the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Templates the `server.py` file onto the Orin host, substituting the `qdrant_port` variable for the Qdrant connection URL.
2. Sets the `FASTEMBED_CACHE_PATH` to the configured `rag_root` directory.
3. Ensures the FastAPI app initializes the Qdrant collection on startup.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook handles migration scenarios, also templating the raphael-rag server code with the correct Qdrant port and model configuration.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts the vectors into Qdrant's `homelab_knowledge` collection.
4. When the Raphael assistant needs context, it queries `POST /search` on raphael-rag, which performs a cosine-similarity search against Qdrant and returns the most relevant document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that retrieves relevant documents from a knowledge base and injects them into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant used here. |
| **fastembed** | A Python library that provides pre-built embedding models (including BGE) with a simple API. |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional embeddings. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 2 (opposite). Used here to rank document relevance. |
| **Vector / Embedding** | A fixed-length list of numbers (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, RAG alongside

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:55 AM EST.*
