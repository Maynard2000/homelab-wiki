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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

Key behaviours:

- **Incremental sync**: SHA-256 hashes (first 16 chars) of each document are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint.
- **Deletion detection**: Documents that existed in the previous hash cache but are no longer present on disk are identified and removed from the Qdrant index.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Reset mode**: Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

### Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This playbook sets up the application code, ensures the FastEmbed cache directory exists, and configures the Qdrant client connection using the `qdrant_port` variable.
- **`migrate-tier0-to-orin-nano.yml`** — Contains migration logic that also provisions the raphael-rag server.py template with the correct `FASTEMBED_CACHE_PATH` and `qdrant_port` variables templated via Ansible (`{{ rag_root }}/cache`, `{{ qdrant_port }}`).

### Server Setup (`server.py`)

The FastAPI application initializes on startup:

1. Sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. Instantiates the `TextEmbedding` model (`BAAI/bge-small-en-v1.5`).
3. Connects to Qdrant at `http://localhost:6333`.
4. Calls `ensure_collection()` to create the `homelab_knowledge` collection if missing.

### Data Flow Summary

1. `sync_rag.py` runs on lab-runner, collecting and hashing documents.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using BGE-small-en-v1.5.
4. Vectors are upserted into Qdrant's `homelab_knowledge` collection.
5. At query time, Raphael sends search requests to `/search`, which returns semantically relevant context for LLM prompt augmentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence (BAAI). |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the RAG sidecar. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; values closer to 0 mean more similar. |
| **SHA-256** | A cryptographic hash function producing a

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:34 PM EST.*
