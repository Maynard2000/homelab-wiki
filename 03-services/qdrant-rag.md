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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, the BGE query prefix `"Represent this sentence for searching relevant passages: "` is prepended to improve retrieval quality.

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
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag to wipe and rebuild the collection.
- **`SearchReq`** — a query string for semantic search.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` (via SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are also excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key (source + path). A SHA-256 digest (truncated to 16 hex characters) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed—or that are entirely new—are sent to the `/index` endpoint. Deleted files (present in the previous hash cache but absent from the current scan) are tracked and removed from the Qdrant collection via `FilterSelector`. A `reset=True` flag forces a full rebuild.

### Wiki Collection via SSH

OtterWiki documents are not read from a local mount. Instead, `sync_rag.py` SSHes into the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) and runs an inline Python script that walks `/opt/otterwiki/app-data/repository` for all `.md` files, returning them as JSON. This is executed with a 12-second timeout and 4-second connect timeout.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| raphael-rag API | `agx-orin.home` | 8002 |
| Qdrant DB | `agx-orin.home` (localhost) | 6333 |

The `RAG_URL` environment variable in `config.py` defaults to `http://agx-orin.home:8002`. The Qdrant client inside `server.py` connects to `http://localhost:6333`.

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI sidecar to the Orin host. It templates `server.py` with the correct `qdrant_port` and `rag_root` variables, ensuring the embedding cache path and Qdrant connection are set correctly.
- **`migrate-tier0-to-orin-nano.yml`** — includes raphael-rag configuration as part of a broader migration effort, templating the same server code with environment-specific paths.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |

### Runtime Flow

1. **Deploy**: Ansible playbook pushes `server.py` to Orin, installs dependencies, and starts the FastAPI app on port 8002.
2. **Qdrant**: Runs as a separate service on Orin, listening on port 6333. The collection `homelab_knowledge` is auto-created on first request.
3. **Sync**: `sync_rag.py` is invoked from the lab-runner. It scans local repos and SSHes into the wiki host, computes hashes, and POSTs changed documents to `http://agx-orin.home:8002/index`.
4. **Query**: The Raphael assistant sends search queries to the `/search` endpoint, which embeds the query using BGE, performs a cosine similarity search in Qdrant, and returns matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. It stores high-dimensional vectors (embeddings) and supports fast approximate nearest-neighbor queries. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 3

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:54 PM EST.*
