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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This model produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Client URL | `http://localhost:6333` |

### API Endpoints & Data Models

The FastAPI app (`server.py`) exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` body, embeds the query with the BGE prefix, and returns semantically similar chunks from the collection.

The `reset` flag on `/index` allows a full re-index by clearing existing points before inserting new ones.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets are stripped. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing the previous hash cache against the current document set, and their points are removed from Qdrant via a `FilterSelector`.

The `RAG_URL` is resolved from `config.py`, defaulting to `http://agx-orin.home:8002`. The sync tool also resolves a human-readable node label by cross-referencing `inventory.json` on the lab-runner.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` (localhost only) |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

Key variables from `config.py`:

- **`ORIN_HOST`** — defaults to `agx-orin.home`; the host running both Qdrant and raphael-rag.
- **`RAG_URL`** — defaults to `http://{ORIN_HOST}:8002`; used by `sync_rag.py` to reach the indexing API.
- **`WIKI_HOST`** — defaults to `ORIN_NANO_HOST` (`orin-nano.home`); the OtterWiki instance whose markdown pages are pulled into the RAG index.

### Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles deployment of raphael-rag to the Orin host. It templates the server script with the correct `qdrant_port` variable and sets the `FASTEMBED_CACHE_PATH` to the appropriate `rag_root/cache` directory. The playbook **`migrate-tier0-to-orin-nano.yml`** also contains raphael-rag deployment logic, reflecting a migration path where the RAG sidecar was moved or replicated to the Orin Nano tier.

### Operational Flow

1. **Deploy**: Run `deploy-orin-rag.yml` to install raphael-rag on Orin. Qdrant runs as a companion service on port 6333.
2. **Initial index**: Run `sync_rag.py` with `reset=True` to perform a full index of all three sources.
3. **Incremental updates**: Subsequent runs of `sync_rag.py` detect changed, new, and deleted files via hash comparison and push only deltas to `/index`.
4. **Query**: The Raphael assistant calls `/search` on raphael-rag to retrieve relevant context chunks, which are then fed into the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant used here. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:11 AM EST.*
