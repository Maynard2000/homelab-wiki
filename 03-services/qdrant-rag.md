# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` — a convention required by BGE models for asymmetric retrieval.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing the collection before inserting.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | SSH to `WIKI_HOST` | `*.md` in repo dir |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by `source + path`. A SHA-256 digest (first 16 hex chars) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing the previous hash set against the current one and issuing filter-based deletions against Qdrant. A `reset=True` flag bypasses the cache entirely and re-indexes everything.

### Key Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki |

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | all interfaces |

Qdrant is bound to localhost so only the co-located raphael-rag process can reach it. The raphael-rag API on port 8002 is reachable from the lab-runner and other homelab nodes.

### Deployment Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles initial deployment to the Orin host. A migration playbook **`migrate-tier0-to-orin-nano.yml`** exists for moving the RAG stack to the Orin Nano, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}`.

### Sync Invocation

The sync tool is invoked as a lab-runner tool named `sync_rag`. It reads `RAG_URL` from `config.py` to determine the target endpoint. The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

### Data Flow Summary

1. **sync_rag.py** collects and redacts documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. **raphael-rag** embeds each document using `fastembed` (BAAI/bge-small-en-v1.5).
4. Embeddings are upserted into the `homelab_knowledge` collection in Qdrant.
5. At query time, the search endpoint embeds the query string and performs a cosine similarity search, returning the most relevant document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. It stores high-dimensional vectors (embeddings) and finds the nearest matches to a query vector. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **fastembed** | A lightweight Python library that runs embedding models (like BGE) locally without needing a GPU or heavy frameworks. |
| **BAAI/bge-small-en-v1.5** | A compact English embedding model from the Beijing Academy of AI. Produces 384-dimensional vectors suitable for semantic search. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower means more similar. |
| **SHA-256** | A cryptographic hash function. Used here to fingerprint document content so only changed files are re-indexed. |
| **Sidecar** | A companion service that runs alongside another service (here, alongside the LLM on Orin) to provide a supporting capability. |
| **Upsert** | A combination of "update" and "insert" — if the document already

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:33 PM EST.*
