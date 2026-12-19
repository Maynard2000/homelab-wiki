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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns the top-matching chunks from Qdrant.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Key behaviors:

- **Incremental updates**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Deletion detection**: Files present in the previous hash cache but absent from the current scan are removed from the Qdrant collection.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` (resolved from `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002.

### Environment Variables

From `config.py`:

- `RAG_URL` — defaults to `http://{ORIN_HOST}:8002` (i.e., `http://agx-orin.home:8002`)
- `ORIN_HOST` — defaults to `agx-orin.home`
- `WIKI_HOST` — defaults to `ORIN_NANO_HOST` (`orin-nano.home`)

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Installs the raphael-rag application to the Orin host.
2. Templates the `server.py` file, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.
3. Ensures the FastAPI app starts with `ensure_collection()` called at module load time, creating the `homelab_knowledge` collection if needed.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, reflecting a migration path where the RAG sidecar was moved to the Orin Nano tier.

### Running the Sync

The sync is invoked as a tool by the Raphael assistant or manually. It can be run with `reset=True` to force a full re-index (clearing the collection first) or without arguments for an incremental update. The tool resolves the RAG node label from `inventory.json` on lab-runner for logging purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional embeddings. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the smallest English variant (384 dimensions). |
| **FastEmbed** | A lightweight Python library for running embedding models locally without heavy dependencies like PyTorch. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Used here to compare document and query embeddings. |
| **Sidecar** | A companion service deployed alongside another service (here, alongside the LLM inference server on Orin) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here (truncated

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:18 PM EST.*
