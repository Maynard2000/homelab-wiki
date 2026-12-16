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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text`) plus an optional `reset` flag. On reset, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` payload and returns semantically matched chunks from the collection.

### Document Sources & Sync Logic

`sync_rag.py` orchestrates incremental indexing from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem walk |
| `lab-runner` repo | Local filesystem walk |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files (`inventory.json`, `static/sw.js`) are also excluded.

Each document's text is hashed with **SHA-256** (first 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but absent from the current scan) are also tracked and removed from the index.

All document text passes through `redact_text()` before indexing, ensuring secrets and credentials are stripped before they reach the vector store.

### Wiki Collection

Wiki documents are fetched by SSHing into the `WIKI_HOST` (defaults to `orin-nano.home`) and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for all `.md` files. The results are returned as JSON and tagged with `source: "otterwiki"`.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | Orin host |

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration scenarios, templating the Qdrant port via `{{ qdrant_port }}` and the RAG root via `{{ rag_root }}`.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. This is the single integration point — all RAG tool calls in the lab-runner framework hit this URL.

### Running the Sync

The sync is invoked via `sync_rag.py`'s `run()` function, which accepts a `reset` boolean. A full reset clears the hash cache and re-indexes everything. Incremental runs (the default) only push diffs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. 0 = identical direction; 1 = orthogonal. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here for change detection. |
| **Sidecar** | A companion service running alongside a main application, providing supplementary functionality (here, RAG for the assistant). |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the `/index` and `/search` endpoints. |
| **OtterWiki** | A lightweight, Markdown-based wiki engine running on `wiki.home`, serving as one of the document sources. |
| **Incremental sync** | Only re-indexing documents that have changed since the last run, determined by content hashing. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:58 AM EST.*
