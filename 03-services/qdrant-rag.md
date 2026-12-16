# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing the collection before insertion.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing.

Incremental sync is achieved through a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and issuing filter-based deletions to Qdrant.

### Key Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab network.

### Playbooks

Two Ansible playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin node. It templates the server code with the correct `qdrant_port` variable and sets up the application directory structure.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano or Orin hosts. It templates the same `server.py` structure with parameterized Qdrant connection details.

### Running the Sync

The sync pipeline is invoked as a tool from the lab-runner agent:

```bash
# Full rebuild (clears all vectors first)
python -m tools.sync_rag --reset

# Incremental update (only changed/new files)
python -m tools.sync_rag
```

The `run()` function orchestrates collection, hashing, diffing, and HTTP POST to `{RAG_URL}/index`. On reset, it sends `reset: true` in the request body, causing raphael-rag to drop and recreate the collection before inserting all documents.

### Service Dependencies

raphael-rag requires:
1. **Qdrant** running on `localhost:6333` (started before raphael-rag)
2. **fastembed** model cache at `/opt/raphael-rag/cache` (pre-downloaded or fetched on first run)
3. **Network access** from lab-runner to `agx-orin.home:8002` for sync operations
4. **SSH access** from lab-runner to `WIKI_HOST` for OtterWiki document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as fixed-size vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies like PyTorch. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from -1 to 1; higher means more similar. |
| **Embedding** | A dense numerical vector representation of text that captures semantic meaning. Similar texts produce similar vectors. |
| **Sidecar** | A companion service deployed alongside a primary service (here, alongside the

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:43 AM EST.*
