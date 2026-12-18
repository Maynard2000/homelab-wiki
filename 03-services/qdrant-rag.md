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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended asymmetric encoding strategy.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the collection `homelab_knowledge` if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the existing collection is cleared before re-indexing.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` files |

Key behaviors:

- **Incremental hashing**: Each document is SHA-256 hashed (first 16 hex chars). A cache file at `~/.cache/raphael_rag_hashes.json` tracks previous hashes so only changed or new documents are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Stale deletion**: Documents that exist in the hash cache but no longer appear in the collected set are identified and removed from the Qdrant collection.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` (configured as `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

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

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. A separate `migrate-tier0-to-orin-nano.yml` playbook handles migration scenarios, also templating the FastAPI server code with the appropriate Qdrant client URL.

### Running the Sync

The sync is invoked as a tool within the lab-runner framework:

```python
from tools.sync_rag import run
run(reset=False)  # incremental update
run(reset=True)   # full rebuild
```

The `run()` function collects all documents, diffs against the hash cache, and POSTs the changed set to `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

### Service Dependencies

raphael-rag requires:
1. **Qdrant** running locally on port 6333 (started independently, typically via Docker or systemd).
2. **fastembed** Python package with the BGE model downloaded to the cache directory.
3. **Network access** from lab-runner to Orin on port 8002 for the sync pipeline.
4. **SSH access** from lab-runner to `wiki.home` for OtterWiki document collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect document changes efficiently. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical) to 1 (orthogonal). |
| **Sidecar** | A lightweight companion service running alongside another service (here, alongside the LLM inference

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:36 AM EST.*
