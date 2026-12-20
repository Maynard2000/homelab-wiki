# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended to improve retrieval quality:

> `"Represent this sentence for searching relevant passages: "`

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines request/response schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean (defaults to `False`). When `reset` is `True`, the collection is wiped before re-indexing.
- **`SearchReq`** — carries the query string for semantic search.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | same extensions |
| OtterWiki | SSH to `WIKI_HOST` | `*.md` in repo dir |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed from the document text. These hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Stale entries—keys present in the previous hash cache but absent from the current collection—are tracked as `deleted_items` and removed from Qdrant. A full reset (`reset=True`) bypasses the hash cache entirely.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| raphael-rag API | 8002 | HTTP |
| Qdrant | 6333 | HTTP |

### Environment Variables

The key variable is `RAG_URL`, defined in `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

Where `ORIN_HOST` defaults to `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI sidecar to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services to the Orin Nano. This playbook templates the raphael-rag server code, parameterizing the Qdrant connection URL via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`, matching on IP or hostname. Wiki documents are fetched via SSH (`run_ssh`) to the `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`. The SSH call uses a 12-second timeout with a 4-second connect timeout.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. It compares SHA-256 hashes against the local cache to identify changes.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `bge-small-en-v1.5` (384-dim vectors).
5. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
6. Deleted documents are removed via `FilterSelector` on matching `source` + `path`.
7. The hash cache is updated for the next incremental run.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings with fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs, used here to expose the `/index` and `/search` endpoints. |
| **Sidecar** | A lightweight companion service that runs alongside a main application (here, alongside the LLM inference server on Orin). |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **bge-small-en-v1.5** | A compact English embedding model from BAAI (Beijing Academy of AI

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:54 PM EST.*
