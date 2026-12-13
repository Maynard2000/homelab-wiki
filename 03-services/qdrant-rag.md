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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` to align with the BGE asymmetric retrieval convention.

### Qdrant Collection

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The collection is created on first startup if it doesn't already exist (`ensure_collection()`).

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag that wipes the collection before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` files via SSH |

Key behaviors:

- **Incremental hashing**: Each document is SHA-256 hashed (first 16 chars). Only documents whose hash changed since the last run are sent to `/index`. The hash cache lives at `~/.cache/raphael_rag_hashes.json`.
- **Redaction**: All text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Documents that existed in the previous hash cache but are no longer present are identified and removed from the index.
- **Reset mode**: Passing `reset=True` forces a full re-index of all collected documents.

### Environment Variables (from `config.py`)

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `192.168.1.116` (Orin Nano) | OtterWiki SSH target |

## Deployment & Wiring

### Ports

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `orin` (`192.168.1.128`) | 6333 | HTTP (localhost only) |
| raphael-rag | `orin` (`192.168.1.128`) | 8002 | HTTP |

Qdrant is bound to localhost only—no external access. raphael-rag is reachable on the LAN at port 8002.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct `qdrant_port` and `rag_root` variables, ensuring the FastAPI app and Qdrant client are wired to the right endpoints. The playbook `migrate-tier0-to-orin-nano.yml` contains a similar inline template used during the tier-0 migration to Orin Nano.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py` (manually or on schedule).
2. `sync_rag.py` collects `.md`/`.yaml`/`.py` files from `homelab-iac`, `lab-runner`, and OtterWiki (via SSH).
3. Documents are hashed and diffed against the local cache.
4. Changed/new documents are POSTed to `http://192.168.1.128:8002/index`.
5. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
6. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, performs cosine similarity search in Qdrant, and returns the top-k matching passages.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. 0 = identical direction; used for semantic similarity. |
| **SHA-256** | A cryptographic hash function. Used here to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:55 AM EST.*
