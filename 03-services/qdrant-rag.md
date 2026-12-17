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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This model produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended to the query string:

> `Represent this sentence for searching relevant passages: `

This prefix is a BGE-model convention that improves retrieval quality by signalling to the model that the input is a query rather than a passage.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is used. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints & Request Models

raphael-rag exposes a FastAPI interface with the following key request schemas:

| Endpoint | Request Model | Purpose |
|---|---|---|
| `/index` | `IndexReq` | Ingest or reset documents |
| `/search` | `SearchReq` | Semantic similarity search |

The `IndexReq` model accepts a list of `DocItem` objects, each containing a `source` label, a `path` string, and the document `text`. It also accepts a `reset` boolean flag to wipe and rebuild the entire collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | `wiki.home` via SSH | `*.md` files |

Key behaviours:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 hex chars). A cache file at `~/.cache/raphael_rag_hashes.json` tracks previous digests. Only documents whose hash has changed (or all documents on a `--reset` run) are sent to the `/index` endpoint.
- **Stale deletion**: Documents present in the previous hash cache but absent from the current scan are identified and removed from the Qdrant collection.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source for sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed to the network. raphael-rag is reachable on port 8002 from the lab-runner and other internal services.

### Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles deployment of the raphael-rag service to the Orin host. A migration playbook **`migrate-tier0-to-orin-nano.yml`** also contains raphael-rag server code templated with Jinja2 variables (e.g., `{{ rag_root }}`, `{{ qdrant_port }}`), indicating the service was migrated or is available for deployment on the Orin Nano as well.

### Sync Execution

The `sync_rag.py` script is invoked from the lab-runner. It resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable output. The tool is registered as `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via `fastembed`.
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the search endpoint embeds the query (with BGE prefix) and performs a cosine similarity search against the collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **Qdrant** | An open-source vector database optimised for storing and searching high-dimensional vector embeddings. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:20 AM EST.*
