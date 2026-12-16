# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag  │────▶│  Qdrant DB     │   │
│  │  :8002        │     │  :6333         │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                  │
└──────────┼─────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic request schemas:

- **`IndexReq`** — accepts a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.
- **`SearchReq`** — accepts a query string for semantic search against the indexed documents.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets are stripped. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hashes have changed are re-indexed — making incremental syncs fast. Deleted files are detected by comparing previous hashes against the current set and removed from the Qdrant collection via `FilterSelector`.

The `run()` function accepts a `reset` flag for full rebuilds, which clears the hash cache and re-indexes everything.

### Key Configuration Values

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the Orin's network interface at port 8002.

### Deployment Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles initial deployment to the Orin Nano (and by extension the Orin). It templates the `server.py` file with the correct Qdrant port and RAG root path, ensuring the FastAPI app and its dependencies are installed and configured. The playbook `migrate-tier0-to-orin-nano.yml` contains a similar inlined version of the server script for migration scenarios, parameterizing the Qdrant port via `{{ qdrant_port }}`.

### Sync Invocation

The sync pipeline is invoked from the lab-runner toolchain. The `RAG_INDEX_URL` is constructed as `{RAG_URL}/index` (e.g., `http://agx-orin.home:8002/index`). Documents are POSTed as JSON payloads matching the `IndexReq` schema. The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

### Data Flow Summary

1. `sync_rag.py` collects `.md`/`.yaml`/`.yml`/`.py` files from `homelab-iac`, `lab-runner`, and OtterWiki.
2. Text is redacted, hashed, and diffed against the local cache.
3. Changed/new documents are POSTed to `raphael-rag:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. Deleted documents are removed from Qdrant via filter-based deletion.
6. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query and performs cosine similarity search against Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores high-dimensional embeddings and returns the most similar vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose the `/index` and `/search` endpoints. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:12 PM EST.*
