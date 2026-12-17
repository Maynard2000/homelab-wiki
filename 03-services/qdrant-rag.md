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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Client URL | `http://localhost:6333` |

### API Endpoints

The FastAPI app (`server.py`) exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` body, embeds the query, and returns semantically similar chunks from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` orchestrates incremental indexing from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Key sync behaviours:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All document text is passed through `redact_text()` before indexing to strip secrets.
- **Incremental hashing:** SHA-256 digests (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose digest has changed are re-indexed.
- **Stale deletion:** Documents present in the previous hash cache but absent from the current scan are removed from Qdrant via `FilterSelector`.
- **Reset mode:** Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

### Environment Variables (config.py)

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

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Playbooks

Two Ansible playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. It templates `server.py` with the correct `qdrant_port` and `rag_root` variables, sets up the cache directory, and ensures the service is running.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services to the Orin Nano. It includes the raphael-rag server template with the same `ensure_collection` bootstrap logic, parameterised via `{{ qdrant_port }}`.

### Sync Invocation

The sync tool is invoked from the lab-runner toolchain. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json` for human-readable logging. The tool description registered in the runner is:

> *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using `bge-small-en-v1.5` and upserts into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query and returns the top-k semantically relevant chunks from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **Qdrant** | An open-source vector database optimised for storing and searching high-dimensional embedding vectors with fast approximate nearest-neighbour lookup. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **fastembed** | A Python library by Qdrant that provides a simple API for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower means more similar.

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:03 PM EST.*
