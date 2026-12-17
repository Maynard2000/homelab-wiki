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

A single collection named **`homelab_knowledge`** is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at app startup and creates the collection only if it doesn't already exist.

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — Accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — Accepts a search query, embeds it with the BGE query prefix, and returns semantically similar documents from the collection.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | Remote via SSH | All `.md` files |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key (source + path). Its content is hashed with **SHA-256** (truncated to 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (keys present in the previous hash cache but absent from the current scan) are also tracked and removed from the index. A `reset=True` flag forces a full re-index.

### Wiki Collection via SSH

OtterWiki documents are collected remotely. The script SSHes into the wiki host (configured via `WIKI_HOST`, defaulting to `orin-nano.home`) and runs an inline Python snippet that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON. This avoids needing a local clone of the wiki repository.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook also ensures the FastEmbed cache directory exists and the application is configured to connect to the correct Qdrant instance.

The **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar templated version of the RAG server, indicating a migration path or variant deployment targeting the Orin Nano.

### Environment Variables

Key configuration is driven by environment variables loaded from `.env` via `python-dotenv`:

- **`RAG_URL`** — Defaults to `http://{ORIN_HOST}:8002`. Used by `sync_rag.py` to reach the indexing endpoint.
- **`ORIN_HOST`** — Defaults to `agx-orin.home`.
- **`WIKI_HOST`** — Defaults to `ORIN_NANO_HOST` (`orin-nano.home`). Used for SSH-based wiki document collection.

### Running the Sync

The sync tool is invoked as a tool within the lab-runner framework. Calling `run()` with no arguments performs an incremental update. Passing `reset=True` clears the hash cache and re-indexes everything from scratch. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional vector embeddings. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models like BGE. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; values closer to 0 mean more similar. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest, used here to detect file changes efficiently. |
| **Sidecar** | A companion service deployed alongside a primary service (here, alongside the LLM inference

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:21 PM EST.*
