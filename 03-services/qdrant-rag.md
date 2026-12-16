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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This model produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The server creates a single collection named **`homelab_knowledge`** on startup via `ensure_collection()`. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

If the collection does not already exist, the server creates it automatically at boot.

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text` fields) wrapped in an `IndexReq`. Supports a `reset` flag to wipe and rebuild the collection.
- **`/search`** — accepts a `SearchReq` payload for semantic similarity queries against the indexed documents.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents are detected by comparing the current key set against the previous hash cache and removed from the collection.

The `RAG_URL` is resolved from `config.py`, defaulting to `http://agx-orin.home:8002`. The sync script also resolves a human-readable node label from `inventory.json` for logging purposes.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Playbooks

The **`deploy-orin-rag.yml`** playbook handles deployment of the raphael-rag service to the Orin node. It templates the server code with the correct Qdrant port (`{{ qdrant_port }}`) and RAG root path (`{{ rag_root }}`), ensuring the FastAPI app and its cache directory are configured for the target host.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag server code templating, indicating the service was migrated or is available for deployment on the Orin Nano as well. In that playbook, the Qdrant client URL is set to `http://localhost:{{ qdrant_port }}`, maintaining the localhost-only pattern.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py`, which scans local repos and SSH-fetches OtterWiki markdown files.
2. Documents are redacted, hashed, and diffed against the local hash cache.
3. Changed/new documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts the vectors into Qdrant's `homelab_knowledge` collection.
5. Deleted documents are removed from the collection via filter-based deletion.
6. At query time, the Raphael assistant sends search requests to raphael-rag, which embeds the query (with the BGE prefix), searches Qdrant, and returns semantically relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on its training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar. |
| **Embedding** | A fixed-size numerical vector representation of text, capturing semantic meaning. |
| **fastembed** | A Python library for generating text embeddings locally without a GPU server. |
| **Sidecar** | A companion service deployed alongside a main application to extend

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:14 PM EST.*
