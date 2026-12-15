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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for improved retrieval accuracy.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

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

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index by clearing the collection first.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

The sync process works as follows:

1. **Collect** — Walks each source directory, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Wiki documents are fetched via SSH from the wiki host (`WIKI_HOST`, defaults to `orin-nano.home`).
2. **Redact** — All text passes through `redact_text()` before indexing, ensuring secrets never enter the vector store.
3. **Hash & Diff** — Each document is SHA-256 hashed (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes. Only documents whose hash changed (or all documents on `--reset`) are sent to `/index`.
4. **Delete Stale** — Documents that previously existed but are now gone from the source are identified and removed from the Qdrant collection.
5. **Push** — Changed documents are POSTed to `{RAG_URL}/index` in batches.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the Orin's LAN address at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

- Creates the application directory structure under the RAG root path.
- Templates `server.py` with the correct Qdrant port (parameterized as `{{ qdrant_port }}`).
- Sets up the fastembed cache directory at `{{ rag_root }}/cache`.
- Ensures the FastAPI application starts and the collection is initialized.

A migration playbook **`migrate-tier0-to-orin-nano.yml`** also contains raphael-rag deployment logic, reflecting the service's history of being moved between Orin Nano and Orin Nano-tier hosts.

### Runtime Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model file**: `BAAI/bge-small-en-v1.5` (downloaded and cached on first run)
- **Qdrant server**: Must be running on localhost:6333 before raphael-rag starts

### Sync Invocation

The sync tool is invoked as a lab-runner tool (`TOOL_NAME = "sync_rag"`). It can be called with `reset=True` for a full rebuild or left to run incrementally. The tool resolves the RAG node label from `inventory.json` for logging purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **TLD** | Top-Level Domain (not used here, but often confused with TLA). |
| **TLA** | Three-Letter Acronym — short abbreviations like RAG, API, or CLI. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the raphael-rag server. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest;

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:29 AM EST.*
