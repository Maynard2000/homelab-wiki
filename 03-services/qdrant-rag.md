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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following BGE best practices.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the `homelab_knowledge` collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — Accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. It embeds the text, upserts vectors into Qdrant, and optionally clears stale entries.
- **`POST /search`** — Accepts a query string, embeds it with the BGE query prefix, and returns the top-k semantically similar chunks from Qdrant.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It only indexes files with extensions `.md`, `.yaml`, `.yml`, and `.py`, skipping directories like `.git`, `.venv`, `node_modules`, `archive`, and `qdrant_storage`. Each document is hashed (SHA-256, first 16 hex chars) and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint. Deleted files are detected and removed from the index. All text is passed through `redact_text()` before indexing to strip secrets.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002 so that lab-runner and other tools can push documents and query the index.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Installs Qdrant and its dependencies on Orin.
2. Creates the raphael-rag application directory at `/opt/raphael-rag/`.
3. Templates `server.py` with the correct `qdrant_port` variable.
4. Sets up the FastEmbed cache directory.
5. Configures a systemd service to keep raphael-rag running.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, templating the same `server.py` with `{{ rag_root }}` and `{{ qdrant_port }}` variables for environments where the RAG stack runs on Orin Nano instead of Orin.

### Running the Sync

The sync is triggered manually or on a schedule from lab-runner:

```bash
python -m tools.sync_rag          # incremental update
python -m tools.sync_rag --reset  # full rebuild
```

The `--reset` flag clears the hash cache and re-indexes all documents, useful after model changes or collection schema updates.

### Data Flow Summary

1. **sync_rag.py** collects `.md`, `.yaml`, `.yml`, `.py` files from repos and wiki.
2. Documents are redacted, hashed, and diffed against the local cache.
3. Changed docs are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds text using `BAAI/bge-small-en-v1.5` (384-dim).
5. Vectors are upserted into Qdrant's `homelab_knowledge` collection.
6. At query time, the assistant sends a search request to `/search`, receives relevant chunks, and injects them into the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve accuracy and reduce hallucination. |
| **TLD** | Top-Level Domain (e.g., `.home`, `.com`). |
| **TLA** | Three-Letter Acronym (or Three-Letter Initialism). |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the raphael-rag server. |
| **Qdrant** | An open-source vector database optimized for similarity search on embedding vectors. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **Cosine distance** | A similarity metric measuring the

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:01 PM EST.*
