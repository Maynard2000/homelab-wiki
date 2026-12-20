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

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

The FastAPI app defines three Pydantic models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean (default `False`) to wipe and rebuild the collection.
- **`SearchReq`** — a query string for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted via `redact_text()` before indexing.

Incremental sync works by computing a SHA-256 hash (truncated to 16 hex characters) of each document's text. Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed (or all documents on a `--reset` run) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hash keys against current ones and are removed from the collection.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost on the Orin host and is not exposed externally. Only raphael-rag's port 8002 is reachable over the network.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — the primary playbook that deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct `qdrant_port` variable and sets up the application directory structure.
- **`migrate-tier0-to-orin-nano.yml`** — a migration playbook that also provisions the RAG sidecar on the Orin Nano, using the same `BAAI/bge-small-en-v1.5` model and collection configuration. This reflects a historical migration of workloads between the two Orin boards.

### Data Flow

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from all three sources.
2. Changed documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `fastembed`, then upserts the vectors into Qdrant's `homelab_knowledge` collection.
4. When the Raphael assistant needs context, it sends a search query to the `/search` endpoint. raphael-rag embeds the query (with the BGE prefix), performs a cosine similarity search in Qdrant, and returns the top-matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **Qdrant** | An open-source vector database designed for similarity search over high-dimensional embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **BAAI/bge-small-en-v1.5** | A compact English text embedding model from the Beijing Academy of AI. Produces 384-dimensional vectors suitable for semantic search. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite). Lower is more similar. |
| **Sidecar** | A companion service deployed alongside a main application to provide supplementary functionality (here, RAG search for the assistant). |
| **SHA-256** | A cryptographic hash function. Used here to detect document changes by comparing content digests. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **OtterWiki** | A lightweight, Markdown-based wiki application used as the hom

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:34 AM EST.*
