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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is a BGE-specific convention that improves retrieval quality.

### Qdrant Collection

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The collection is created on startup if it doesn't already exist (`ensure_collection()`).

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only changed or new files are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Files removed from repos are detected by comparing old vs. new hash keys and deleted from the Qdrant collection.
- **Reset mode**: Passing `reset=True` clears the entire collection and re-indexes everything from scratch.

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

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the lab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Installs the raphael-rag application on Orin.
2. Templates `server.py` with the correct `qdrant_port` variable.
3. Sets up the FastAPI app with the BAAI/bge-small-en-v1.5 model.
4. Ensures the Qdrant client connects to `http://localhost:{qdrant_port}`.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, reflecting a migration path where RAG services were considered for placement on the Orin Nano. The current canonical configuration places it on the **Orin** (`agx-orin.home`).

### Service Flow

1. **Qdrant** starts as a standalone service on Orin, listening on `:6333`.
2. **raphael-rag** starts as a FastAPI app on Orin, listening on `:8002`. On startup, it instantiates the `TextEmbedding` model and ensures the `homelab_knowledge` collection exists.
3. **sync_rag.py** is invoked from lab-runner (manually or via tool call). It collects documents, computes hashes, and POSTs changed documents to `http://agx-orin.home:8002/index`.
4. Raphael assistant queries the RAG system via the `/search` endpoint for semantic retrieval during conversations.

### Data Flow Summary

```
lab-runner (sync_rag.py)
  │
  ├─ reads ~/homelab-iac/**/*.md,*.yaml,*.yml,*.py
  ├─ reads ~/lab-runner/**/*.md,*.yaml,*.yml,*.py
  ├─ SSH → wiki.home → reads /opt/otterwiki/app-data/repository/**/*.md
  │
  ├─ redact_text() on all content
  ├─ SHA-256 diff against ~/.cache/raphael_rag_hashes.json
  │
  └─ POST /index → agx-orin.home:8002
                      │
                      ├─ fastembed → 384-dim vectors
                      └─ upsert → Qdrant :6333 (homelab_knowledge)
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and allows fast nearest-neighbor queries. |
| **FastAPI** | A modern Python

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:20 PM EST.*
