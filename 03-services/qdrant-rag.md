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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` — a convention required by the BGE model family for asymmetric retrieval.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

| Model | Fields | Purpose |
|---|---|---|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | query text | Semantic search request |

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | Same extensions |
| `otterwiki` | `wiki.home` via SSH | `*.md` files |

Key behaviours:

- **Incremental hashing**: SHA-256 digests (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose digest changed are re-indexed.
- **Skip directories**: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Redaction**: All text passes through `redact_text()` before indexing, preventing secrets from entering the vector store.
- **Deleted file detection**: Files present in the previous hash cache but absent from the current scan are removed from Qdrant via `FilterSelector` + `FieldCondition` on the `path` field.
- **Reset mode**: Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed on the network. raphael-rag is reachable on the LAN at port 8002 for the sync pipeline and any client that needs semantic search.

### Playbooks

The `deploy-orin-rag.yml` playbook in `homelab-iac/playbooks/` deploys the raphael-rag service to the Orin host. It templates the FastAPI server file, substituting `{{ rag_root }}` for the installation path and `{{ qdrant_port }}` for the Qdrant connection port. The `migrate-tier0-to-orin-nano.yml` playbook contains a similar template used during the migration of tier-0 services to the Orin Nano, confirming the same architecture pattern.

### Startup Flow

1. `server.py` sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. The `TextEmbedding` model loads (or downloads on first run).
3. `QdrantClient` connects to `http://localhost:6333`.
4. `ensure_collection()` creates `homelab_knowledge` if missing.
5. FastAPI begins serving on port 8002.

### Typical Sync Invocation

```bash
# Incremental sync (only changed files)
python -m tools.sync_rag

# Full rebuild
python -m tools.sync_rag --reset
```

The script resolves the RAG node label from `inventory.json` for logging, then POSTs batches of `DocItem` objects to `{RAG_URL}/index`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector database optimised for storing and searching high-dimensional embeddings with fast approximate nearest-neighbour lookups. |
| **FastAPI** | A modern Python web framework for building APIs, chosen here for its async support and automatic OpenAPI docs. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **fastembed** | A Python library that runs embedding models locally (no API calls), used here to generate vectors from document text. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range 0–2; lower means more similar. Preferred for normalised text embeddings. |
| **Sidecar** | A companion service deployed alongside another service (here, alongside the LLM inference server on Orin) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function. Used here (truncated to 16 hex chars) to detect file changes without re-indexing unchanged content. |
| **FilterSelector** | A

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:57 AM EST.*
