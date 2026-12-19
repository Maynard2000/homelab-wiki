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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy with BGE models.

### Qdrant Collection

On startup, `ensure_collection()` checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental hashing**: Each document's text is SHA-256 hashed (first 16 chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to `/index`.
- **Redaction**: All text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Stale deletion**: Documents that existed in the previous hash cache but are no longer present in the source repos are identified and removed from the index.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.
- **Reset mode**: Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP (FastAPI) |

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Provisions the raphael-rag application directory on Orin.
2. Writes the `server.py` FastAPI application with the correct `qdrant_port` templated from Ansible variables.
3. Sets up the `FASTEMBED_CACHE_PATH` under `{{ rag_root }}/cache`.
4. Ensures the embedding model is available and the Qdrant client connects to `http://localhost:{{ qdrant_port }}`.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag configuration, reflecting a migration path where RAG services were evaluated for placement on Orin Nano. The current canonical deployment targets Orin (`agx-orin.home`).

### Running the Sync

The sync is invoked as a tool by the Raphael assistant or manually from lab-runner:

```bash
python -m tools.sync_rag          # incremental update
python -m tools.sync_rag --reset  # full rebuild
```

The tool resolves the RAG node label from `inventory.json` for logging, then POSTs the batch of changed documents to `{RAG_URL}/index`.

### Data Flow Summary

1. **sync_rag.py** collects and hashes documents from three sources.
2. Changed docs are POSTed to `http://agx-orin.home:8002/index`.
3. **raphael-rag** embeds each document chunk using `BAAI/bge-small-en-v1.5`.
4. Vectors are upserted into the `homelab_knowledge` collection in Qdrant.
5. At query time, the assistant sends a search request to `/search`, which returns semantically relevant passages for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is a lightweight English model producing 384-dim vectors. |
| **Cosine distance** | A similarity metric measuring

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:49 AM EST.*
