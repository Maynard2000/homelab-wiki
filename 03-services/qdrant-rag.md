# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag  │────▶│  Qdrant DB     │   │
│  │  :8002        │     │  :6333         │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                  │
└──────────┼─────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended asymmetric encoding strategy.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text`), plus an optional `reset` flag to wipe and rebuild the collection.
- **`/search`** — accepts a `SearchReq` payload and returns semantically matched documents from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets never enter the vector store. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and removed from the collection.

The `reset` flag forces a full re-index, clearing the collection and re-uploading everything.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

Qdrant listens only on localhost from raphael-rag's perspective. The raphael-rag API on port 8002 is reachable over the network for the sync pipeline and assistant queries.

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code, substituting the `qdrant_port` variable and setting `rag_root` for the cache path.
- **`migrate-tier0-to-orin-nano.yml`** — includes raphael-rag server code templating as part of a broader migration effort, ensuring the RAG sidecar is correctly configured on the target Orin Nano hardware.

Both playbooks use Jinja2 templating to inject host-specific values (ports, paths) into the `server.py` source before deployment.

### Runtime Dependencies

The raphael-rag service requires:

- **FastAPI** + **Uvicorn** — web framework and ASGI server
- **fastembed** — embedding model inference (downloads BAAI/bge-small-en-v1.5 on first run)
- **qdrant-client** — Python client for Qdrant vector DB communication
- **Pydantic** — request/response model validation

The sync pipeline on lab-runner depends on:

- Standard library (`hashlib`, `urllib.request`, `pathlib`, `json`)
- `config.py` for environment-driven URLs
- SSH access to the OtterWiki host for remote document collection

### Operational Notes

The sync pipeline is designed to be idempotent and incremental. Running it repeatedly without changes results in zero documents being pushed. The hash cache persists across runs, making it efficient for periodic cron-based or tool-invoked syncs. The `TOOL_DESC` string in `sync_rag.py` describes it as: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and finds the nearest matches to a query vector. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose the `/index` and `/search` endpoints. |
| **ASGI** | Asynchronous Server Gateway Interface — the async Python web server standard that Uvicorn implements. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is a lightweight English model producing 384-dim vectors. |
| **fastembed** | A Python library

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:44 AM EST.*
