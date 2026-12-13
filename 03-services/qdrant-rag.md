# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix string — `"Represent this sentence for searching relevant passages: "` — is prepended to the query text before embedding, following the BGE model's recommended retrieval convention.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at module load time, so the collection is guaranteed to exist before any requests are served.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, and `text` fields) and an optional `reset` boolean flag. When `reset` is true, the existing collection is wiped before re-indexing.

### Document Sources

The `sync_rag.py` pipeline collects from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also explicitly skipped. All document text is passed through a `redact_text()` function before indexing to strip sensitive content.

### Incremental Sync & Hash Cache

Each document's text is SHA-256 hashed (truncated to 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Stale documents — those present in the previous hash cache but no longer found on disk — are identified and removed from the Qdrant collection. A `reset=True` flag forces a full rebuild.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | 0.0.0.0 |

Qdrant is bound to localhost only, ensuring it is not reachable from the network. raphael-rag listens on port 8002 and is referenced by `RAG_URL` in `config.py`, which defaults to `http://192.168.1.128:8002`.

### Ansible Playbooks

The service is deployed via the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. A separate **`migrate-tier0-to-orin-nano.yml`** playbook also contains the raphael-rag server definition, reflecting a migration path that moved the service to Orin.

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner's tool system. It uses `urllib.request` to POST JSON payloads to `RAG_URL + "/index"`. The wiki document collection step SSHes into the `WIKI_HOST` (defaults to the Orin Nano at `192.168.1.116`) and runs a Python one-liner to read all `.md` files from the OtterWiki repository directory, returning them as JSON over stdout.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API |
| `WIKI_HOST` | Orin Nano IP | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Model cache dir |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic request validation via Pydantic. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower means more similar. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:44 AM EST.*
