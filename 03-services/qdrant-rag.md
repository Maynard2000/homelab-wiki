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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval accuracy.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first boot if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines three request/response models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem`s plus a `reset` boolean (defaults to `False`). When `reset` is `True`, the entire collection is wiped before re-indexing.
- **`SearchReq`** — a query string used to perform semantic search against the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | Formats |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key and hashed with SHA-256 (truncated to 16 hex characters). The hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Stale entries — keys present in the previous hash cache but absent from the current document set — are collected and sent for deletion. A full `reset=True` run bypasses the cache entirely.

### Wiki Collection

OtterWiki documents are fetched over SSH from `WIKI_HOST` (defaults to `orin-nano.home`). A remote Python one-liner walks the repository directory, reads all `.md` files, and returns them as JSON. The sync script then redacts and indexes them under the source label `otterwiki`.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | all interfaces |

### Ansible Playbooks

Two playbooks handle deployment on Orin:

- **`deploy-orin-rag.yml`** — the primary playbook that installs and configures the raphael-rag FastAPI sidecar on the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — a migration playbook that also provisions the RAG stack (same `server.py` structure, parameterized with `{{ rag_root }}` and `{{ qdrant_port }}` Jinja2 variables).

Both playbooks template the `server.py` file inline, ensuring the collection, embedding model, and Qdrant client URL are set consistently.

### Environment Variables

The key configuration variable is `RAG_URL` in `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

This defaults to `http://agx-orin.home:8002`. The `sync_rag.py` script derives the index endpoint as `{RAG_URL}/index`.

### Sync Execution

`sync_rag.py` is invoked as a tool from the lab-runner agent. The `run()` function accepts a `reset` keyword argument. It collects all documents, diffs against the hash cache, and POSTs the changed set to the `/index` endpoint. The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **Qdrant** | An open-source vector similarity search engine. It stores high-dimensional vectors (embeddings) and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **Sidecar** | A companion service deployed alongside a primary service (here, alongside the LLM inference server on Orin). |
| **Embedding** | A fixed-size numerical vector that represents the semantic meaning of a text fragment. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A value of 0 means identical direction (most similar); higher values mean less similar. |
| **bge-small-en-v1.5** | A compact English embedding model from BAAI (Beijing Academy of Artificial Intelligence). Produces 384-dimensional vectors. |
| **fastembed** | A lightweight Python library for generating embeddings locally without a GPU server. |
| **SHA-256** | A cryptographic hash function. Used here to detect document changes

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:09 PM EST.*
