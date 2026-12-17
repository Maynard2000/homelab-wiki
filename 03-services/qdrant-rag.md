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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following BGE best practices.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the `homelab_knowledge` collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document is SHA-256 hashed (first 16 hex chars) and compared against a local hash cache at `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current scan) are also tracked for deletion.

All document text is passed through `redact_text()` before indexing, ensuring secrets are stripped.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin host running Qdrant + RAG |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Installs Qdrant and its dependencies on the Orin host.
2. Deploys the raphael-rag FastAPI application to `/opt/raphael-rag/`.
3. Sets up the `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
4. Configures the Qdrant client to connect via `http://localhost:{{ qdrant_port }}`.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, templating the Qdrant port and cache path from Ansible variables. This playbook was used during the migration of tier-0 services to the Orin Nano.

### Running the Sync

The sync pipeline is invoked as a tool from the lab-runner agent. It can be run in two modes:

- **Incremental** (default): only indexes documents whose hash has changed since the last run.
- **Full reset** (`reset=True`): re-indexes all documents and clears the previous hash cache.

The sync tool resolves the RAG node label from `inventory.json` for logging purposes, mapping the IP in `RAG_URL` back to a hostname.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using `BAAI/bge-small-en-v1.5`.
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to `/search`, receives relevant chunks, and injects them into the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI Intelligence. `bge-small-en-v1.5` is the lightweight English variant. |
| **fastembed** | A Python library that provides fast, local embedding generation using ONNX-optimized models. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and supports fast approximate nearest-neighbor queries. |
| **Cosine

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:30 AM EST.*
