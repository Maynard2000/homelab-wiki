# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — Accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — Accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` (from `/opt/otterwiki/app-data/repository`) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also explicitly skipped. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

To avoid re-embedding unchanged files, `sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Each document's text is hashed (first 16 hex characters) and compared against the previous run. Only documents with a changed digest — or all documents when `reset=True` — are sent to the `/index` endpoint. Stale entries (files that no longer exist) are detected and removed from the index.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant binds to localhost only, so it is not reachable from other nodes. Only raphael-rag's port 8002 is exposed for external access.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` uses to reach the `/index` endpoint. The `WIKI_HOST` variable (defaulting to `orin-nano.home`) controls where OtterWiki documents are fetched from via SSH.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar template, reflecting the migration history of the RAG service.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It uses `run_ssh()` to pull OtterWiki markdown files remotely, then POSTs the full document set to raphael-rag. The tool supports a `reset` parameter for full re-indexing when the embedding model or collection configuration changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search rather than exact-match lookups. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API with automatic request validation via Pydantic. |
| **Fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy ML frameworks. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant used here. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests across sync runs. |
| **Sidecar** | A companion service deployed alongside another service (here, Qdrant) to add functionality without modifying the primary service. |
| **Idempotent Sync** | A design where running the sync multiple times produces the same result — unchanged files are skipped, and only new or modified content is re

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:27 AM EST.*
