# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼──────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| Dimensions | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at module load time and creates the collection only if it doesn't already exist.

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic similarity queries against the indexed documents.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` files via SSH |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text passes through `redact_text()` before indexing to strip secrets.

Incremental sync is achieved via SHA-256 hashing. A hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous keys against current ones and removed from the collection. A full `--reset` rebuild is also supported.

Wiki documents are fetched over SSH from the `WIKI_HOST` (defaults to `orin-nano.home`), which runs the OtterWiki instance. The script executes a Python one-liner remotely to collect all `.md` files as JSON, then redacts and indexes them locally.

## Deployment & Wiring

### Ports & Network

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | all interfaces |

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The raphael-rag server itself connects to Qdrant at `http://localhost:6333`, so Qdrant never needs to be exposed externally.

### Ansible Playbooks

Two playbooks manage deployment on Orin:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin Nano (or Orin) host. It templates the server code with the correct `qdrant_port` and `rag_root` variables.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG) to the Orin Nano. It re-templates the server code with updated paths and port configuration.

Both playbooks use Jinja2 templating to inject host-specific values (e.g., `{{ rag_root }}`, `{{ qdrant_port }}`) into the Python source at deploy time.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Model cache dir |

### Dependencies

The raphael-rag server requires: `fastapi`, `pydantic`, `fastembed`, and `qdrant-client`. The sync pipeline uses only Python standard library (`hashlib`, `urllib.request`, `json`, `pathlib`) plus the lab-runner's internal `_exec` module for SSH and redaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. It stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies like PyTorch. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:21 PM EST.*
