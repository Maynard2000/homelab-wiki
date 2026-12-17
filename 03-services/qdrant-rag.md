# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This model produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The server creates a single collection named **`homelab_knowledge`** on startup via `ensure_collection()`. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models & Endpoints

raphael-rag exposes a FastAPI interface with these Pydantic models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — used for semantic search queries.

The primary endpoint is **`/index`**, which accepts a batch of documents. When `reset` is `True`, the existing collection is wiped before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but absent from the current scan) are also tracked and removed from the index.

Wiki documents are collected by SSH-ing into `WIKI_HOST` (defaults to `orin-nano.home`) and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| raphael-rag API | 8002 | `agx-orin.home` |
| Qdrant DB | 6333 | `agx-orin.home` (localhost) |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` defaults to `agx-orin.home`. This is the URL that `sync_rag.py` uses to reach the `/index` endpoint.

### Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** Ansible playbook, which provisions raphael-rag on the Orin Nano (or Orin) host. The playbook templates the `server.py` file, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. A separate **`migrate-tier0-to-orin-nano.yml`** playbook handles migration scenarios, embedding the same server template with identical structure.

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents.
2. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via `fastembed`.
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection on `localhost:6333`.
5. At query time, the Raphael assistant sends search requests to raphael-rag, which performs cosine-similarity lookup and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag HTTP endpoints. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Used here to compare document and query embeddings. |
| **Sidecar** | A companion service running alongside another service on the same host, providing auxiliary functionality (here, embedding and search for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here (truncated to 16 hex chars) to detect document changes between sync runs. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Pydantic

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:50 PM EST.*
