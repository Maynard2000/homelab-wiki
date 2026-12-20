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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional reset) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the entire collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | `wiki.home` via SSH | All `.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed files are re-indexed.
- **Deletion detection**: Files removed from source repos are identified and deleted from the Qdrant collection.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP (FastAPI) |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the Orin's network interface at port 8002.

### Ansible Playbooks

The `deploy-orin-rag.yml` playbook handles deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct Qdrant port and RAG root path, ensuring the FastAPI app and its dependencies are installed and configured. The playbook uses Jinja2 variables like `{{ qdrant_port }}` and `{{ rag_root }}` for environment-specific values.

The `migrate-tier0-to-orin-nano.yml` playbook also contains raphael-rag deployment logic, reflecting a migration of the RAG workload to the Orin Nano tier.

### Service Flow

1. **Startup**: raphael-rag launches, initializes the `fastembed` model, connects to Qdrant, and ensures the `homelab_knowledge` collection exists.
2. **Sync**: `sync_rag.py` is invoked (manually or via the Raphael tool system). It collects docs, diffs against the hash cache, and POSTs changed documents to `/index`.
3. **Query**: When Raphael needs context, it sends a search request to `/search`. raphael-rag embeds the query, searches Qdrant, and returns matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before answering, improving accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic function that produces a fixed-size fingerprint of data, used here to detect file changes. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for raphael-rag's async support and automatic docs. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, used to compare embeddings. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity search. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Qdrant** | An open-source vector database optimized for fast approximate nearest-neighbor search on embedding vectors. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM on Orin) to provide supplementary functionality. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files rather than manual setup. |
| **SSH** | Secure Shell

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:23 PM EST.*
