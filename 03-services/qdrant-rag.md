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
└──────────┼───────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a BGE-specific prefix is prepended: `"Represent this sentence for searching relevant passages: "`.

### Qdrant Collection

The single collection is named `homelab_knowledge`, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The collection is auto-created on startup via `ensure_collection()` if it does not already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, and `text` fields) and an optional `reset` boolean. When `reset` is true, the collection is cleared before indexing.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the lab-runner and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | Remote via SSH | `.md` files only |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (truncated to 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched over SSH from the wiki host (`WIKI_HOST`, defaulting to Orin Nano at `192.168.1.116`), reading from `/opt/otterwiki/app-data/repository`.
- **Deletion tracking**: Files that previously existed but are now gone are identified and removed from the Qdrant index.
- **Reset mode**: Passing `reset=True` clears the hash cache and re-indexes everything from scratch.

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | Orin Nano IP | OtterWiki SSH target |
| `SSH_USER` | Current user | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag service on the Orin host. The `migrate-tier0-to-orin-nano.yml` playbook contains a templated version of the server code that parameterizes the Qdrant port via `{{ qdrant_port }}` and the RAG root via `{{ rag_root }}`, supporting migration scenarios.

### Data Flow Summary

1. **sync_rag.py** (lab-runner) collects and hashes documents from homelab-iac, lab-runner, and OtterWiki.
2. Changed documents are POSTed to `http://192.168.1.128:8002/index`.
3. **raphael-rag** (Orin) embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. When the Raphael assistant needs context, it queries `/search` on raphael-rag, which performs a cosine similarity search against Qdrant and returns the most relevant document chunks.

### Dependencies

- **Python packages**: `fastapi`, `fastembed`, `qdrant-client`, `pydantic`
- **Model file**: `BAAI/bge-small-en-v1.5` (auto-downloaded by fastembed, cached at `/opt/raphael-rag/cache`)
- **Qdrant server**: Running on localhost:6333 on the Orin host

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. It stores numerical embeddings and finds the most similar ones to a query vector. |
| **Vector / Embedding** | A list of numbers (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's HTTP API

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:17 PM EST.*
