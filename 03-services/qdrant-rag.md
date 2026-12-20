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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval accuracy — a technique recommended by the BGE model family. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The collection is auto-created by `ensure_collection()` at app startup if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional reset) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset` flag allows full re-indexing. The `/search` endpoint accepts a `SearchReq` for semantic queries.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and performs incremental indexing:

1. **Collect** — Gathers documents from three sources:
   - `homelab-iac` repo (`~/homelab-iac`)
   - `lab-runner` repo (`~/lab-runner`)
   - OtterWiki (`wiki.home`) via SSH to `/opt/otterwiki/app-data/repository`
2. **Filter** — Only `.md`, `.yaml`, `.yml`, `.py` files are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. `inventory.json` and `static/sw.js` are explicitly excluded.
3. **Redact** — All document text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.
4. **Hash & diff** — Each document is SHA-256 hashed (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes. Only new or changed documents are sent to `/index`. Deleted files are detected and removed from the collection.
5. **Push** — Changed documents are POSTed to `{RAG_URL}/index`.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source for sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag communicates with Qdrant via `http://localhost:6333` using the `qdrant-client` Python library.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. Sets up the application directory, installs dependencies, and configures the service.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. Uses templated variables like `{{ rag_root }}` and `{{ qdrant_port }}` for flexible deployment paths.

### File Layout on Orin

```
/opt/raphael-rag/
├── server.py          # FastAPI application
├── cache/             # fastembed model cache
└── ...
```

### Running the Sync

The sync is triggered from lab-runner as a tool call (`TOOL_NAME = "sync_rag"`). It can run in incremental mode (default) or with `reset=True` for a full re-index. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Dependencies

- **Python**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant vector database (running on port 6333)
- **Network**: SSH access from lab-runner to `WIKI_HOST` for OtterWiki document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **BGE** | BAAI General Embeddings — a family of embedding models by the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical, 1 = opposite. |
| **Vector embedding** | A numerical representation (array of floats) of text that captures semantic meaning. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:15 AM EST.*
