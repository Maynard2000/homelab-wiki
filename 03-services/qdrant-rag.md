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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended asymmetric encoding strategy.

### Qdrant Collection

On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` | Local filesystem scan (`~/lab-runner`) |
| `otterwiki` | SSH into `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted via `redact_text()` before indexing.

Incremental sync is achieved by maintaining a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hashes against the current file set and removed from Qdrant accordingly. A `reset=True` flag forces a full re-index.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | `6333` | `agx-orin.home` (localhost only) |
| raphael-rag | `8002` | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the single configuration point that `sync_rag.py` and the Raphael assistant use to reach the RAG API.

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto Orin, substituting the `qdrant_port` variable and setting the `rag_root` path. The `migrate-tier0-to-orin-nano.yml` playbook contains an earlier version of the same server code, reflecting the migration history from Orin Nano to the full Orin.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py` (manually or on schedule).
2. The script collects `.md`, `.yaml`, `.yml`, `.py` files from `homelab-iac`, `lab-runner`, and OtterWiki.
3. Documents are hashed; only changed/new files are batched.
4. The batch is POSTed to `http://agx-orin.home:8002/index`.
5. raphael-rag embeds each chunk using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
6. At query time, the Raphael assistant sends a search request to the same endpoint; raphael-rag returns semantically relevant chunks for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional embeddings. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the RAG sidecar. |
| **Fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing auxiliary functionality (here, embedding and search). |
| **SHA-256** | A cryptographic hash function used to fingerprint document content for change detection. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Orin** | NVIDIA Jetson AGX Orin — the edge AI compute module hosting Qdrant and raphael-rag in this homelab. |
| **lab-runner** | The homelab node that executes automation scripts, including the RAG sync pipeline. |
| **OtterWiki** | A lightweight wiki engine used as a knowledge source for

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:20 PM EST.*
