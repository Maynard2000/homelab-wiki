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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This model produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended to improve retrieval quality:

> `Represent this sentence for searching relevant passages: `

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at application startup and creates the collection only if it does not already exist.

### API Endpoints & Request Models

raphael-rag exposes a FastAPI application with at least two key endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the existing collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic queries against the indexed documents.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and performs incremental updates:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `wiki.home` (`/opt/otterwiki/app-data/repository`) | SSH + remote Python |

**File filtering rules:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Skipped files:** `inventory.json`, `static/sw.js`

All document text is passed through `redact_text()` before indexing to strip secrets.

**Incremental hashing:** Each document is keyed by its source and relative path. A SHA-256 digest (first 16 hex characters) is computed and cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose digest has changed (or all documents on a `--reset` run) are sent to the `/index` endpoint. Deleted files are detected by comparing the current key set against the previous hash cache, and stale entries are removed from Qdrant.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Deployment Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles initial deployment to the Orin host. A migration playbook **`migrate-tier0-to-orin-nano.yml`** also templates the raphael-rag server code, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Runtime Dependencies

- **Python libraries:** `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model file:** `BAAI/bge-small-en-v1.5` (downloaded and cached on first run)
- **Qdrant server:** must be running on `localhost:6333` before raphael-rag starts

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner toolchain. It resolves the RAG node label from `inventory.json` for logging, collects documents from all three sources, diffs against the hash cache, and POSTs the delta to `{RAG_URL}/index`. A full reset can be triggered with the `reset=True` parameter, which clears the collection and re-indexes everything.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents (retrieved from a knowledge base) alongside its prompt, improving factual accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Embedding** | A numerical vector (list of floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without needing a GPU or external API. |
| **SHA-256** | A cryptographic hash function. Used here to detect when a file's content has changed. |
| **Sidecar** | A companion service that runs alongside another service (here, alongside the LLM inference server) to provide supplementary functionality. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **IaC** | Infrastructure as Code — managing

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:35 AM EST.*
