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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query, embeds it with the BGE query prefix, and returns the top-matching chunks from Qdrant by cosine similarity.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki (`wiki.home`) | SSH into wiki host, read `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `node_modules`, `archive`, and `qdrant_storage` are skipped. Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets.

Incremental sync is achieved by maintaining a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set, and stale vectors are removed from Qdrant. A `--reset` flag forces a full re-index.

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

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable over the LAN for sync operations from lab-runner.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Ensures the Qdrant service is running on Orin.
2. Deploys the raphael-rag FastAPI application to `/opt/raphael-rag/` on Orin.
3. Sets up the model cache directory at `/opt/raphael-rag/cache`.
4. Configures the Qdrant client to connect via `http://localhost:{qdrant_port}`.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, reflecting a migration path where RAG services were evaluated across Orin and Orin Nano nodes. The playbook templates the server code with the correct `qdrant_port` variable and sets `FASTEMBED_CACHE_PATH` to `{{ rag_root }}/cache`.

### Service Startup

The raphael-rag app initializes the embedding model and ensures the Qdrant collection exists at import time (module-level `ensure_collection()` call). This means the service is ready to accept requests immediately after the FastAPI process starts — no separate migration or initialization step is needed.

### Data Flow Summary

1. **lab-runner** triggers `sync_rag.py` (manually or via scheduled task).
2. `sync_rag.py` collects `.md`/`.yaml`/`.py` files from homelab-iac, lab-runner, and OtterWiki.
3. Files are redacted, hashed, and diffed against the local hash cache.
4. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
5. raphael-rag embeds each document chunk using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
6. When Raphael needs context, it calls `POST /search` on raphael-rag, which returns semantically relevant chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional vector embeddings. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of AI Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **FastAPI

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:49 PM EST.*
