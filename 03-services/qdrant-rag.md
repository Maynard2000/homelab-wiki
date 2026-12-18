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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection only if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag that wipes and rebuilds the entire collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` files |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Deletion detection**: Files present in the previous hash cache but absent from the current scan are removed from the Qdrant collection via `FilterSelector`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents and clears the hash cache.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | network |

Qdrant is intentionally bound to localhost — only raphael-rag communicates with it. The raphael-rag API on port 8002 is reachable from the lab network so that lab-runner can push documents and the Raphael assistant can query for context.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles deployment to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains raphael-rag setup logic, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py` (manually or on schedule).
2. `sync_rag.py` collects `.md`/`.yaml`/`.py` files from `homelab-iac`, `lab-runner`, and OtterWiki (via SSH).
3. Documents are hashed and compared against the local cache.
4. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
5. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
6. Deleted documents are removed via filter-based deletion.
7. When Raphael needs context, it POSTs to `/search`, receives semantically relevant chunks, and injects them into the LLM prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more semantically similar. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's HTTP API. |
| **Fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy ML framework. |
| **Sidecar** | A supporting service that runs alongside a primary application (here, alongside the Raphael assistant) to provide a specific capability. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content digests. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:39 AM EST.*
