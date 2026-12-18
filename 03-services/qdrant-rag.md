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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries for better retrieval accuracy.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the collection `homelab_knowledge` if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | SSH to `WIKI_HOST` | `*.md` files |

It skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document's text is redacted via `redact_text()` before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which files have changed, so only new or modified documents are sent to the `/index` endpoint. Deleted files are detected and removed from the Qdrant collection via `FilterSelector`.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin host running Qdrant + RAG |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable on the homelab network.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, templating the Qdrant port and RAG root path via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Data Flow

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from three sources.
2. Changed documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using `fastembed` (BAAI/bge-small-en-v1.5) and upserts vectors into Qdrant at `localhost:6333`.
4. When Raphael needs context, it sends a search query to `POST /search` on raphael-rag, which returns the most relevant document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Embedding** | A fixed-size numerical vector (here, 384 dimensions) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic request validation and async support. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function used to fingerprint document content so the sync pipeline can detect changes. |
| **Upsert** | A database operation that inserts a new record or updates an existing one if it already exists. |
| **BGE** | BAAI General Embeddings — a family of open-source embedding models from the Beijing Academy of Artificial Intelligence. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:36 AM EST.*
