# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼──────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality — a standard practice with BGE models.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist:

```python
qdrant.create_collection(
    COLLECTION,
    vectors_config=VectorParams(size=384, distance=Distance.COSINE)
)
```

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing the collection first.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | `wiki.home` via SSH | `.md` |

Key behaviours:

- **Incremental hashing**: Each document is SHA-256 hashed (first 16 hex chars). Only documents whose hash differs from the previous run are sent to `/index`. The hash cache is stored at `~/.cache/raphael_rag_hashes.json`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`) by reading `/opt/otterwiki/app-data/repository` for `.md` files.
- **Stale deletion**: Documents present in the previous hash cache but absent from the current scan are identified and removed from the Qdrant collection.
- **Reset mode**: Passing `reset=True` forces a full re-index of all collected documents.

### Key Configuration Values

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | `6333` | HTTP (localhost only) |
| raphael-rag | `8002` | HTTP |

Qdrant listens on `localhost:6333` and is not exposed externally. raphael-rag binds to port 8002 on the Orin host.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server template, reflecting a historical migration of tier-0 services.

### Data Flow Summary

1. **Deploy**: `deploy-orin-rag.yml` pushes `server.py` to Orin, which starts the FastAPI app and ensures the `homelab_knowledge` collection exists in Qdrant.
2. **Sync**: `sync_rag.py` runs on lab-runner, collects and hashes documents from three sources, and POSTs changed documents to `http://agx-orin.home:8002/index`.
3. **Query**: At inference time, the Raphael assistant sends search queries to the `/search` endpoint, receiving semantically relevant document chunks to augment the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbour queries. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
| **Sidecar** | A companion service running alongside a primary service on the same host, providing supplementary functionality (here, embedding and search for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:19 AM EST.*
