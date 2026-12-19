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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy (the BGE asymmetric retrieval pattern).

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviours:

- **Incremental hashing**: A SHA-256 digest (first 16 chars) of each document's text is cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash has changed are re-indexed.
- **Redaction**: All text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Documents that existed in the previous hash cache but are no longer present in the source are identified and removed from the Qdrant collection.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | Host running OtterWiki |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook provisions the raphael-rag application on the Orin host, including the FastAPI server script and its dependencies. The playbook templates the Qdrant client URL using a `{{ qdrant_port }}` variable and sets the `FASTEMBED_CACHE_PATH` to `{{ rag_root }}/cache`.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag server code, indicating a migration path or historical deployment to the Orin Nano. The server code in both playbooks is structurally identical — same model, same collection config, same FastAPI app title pattern.

### Sync Execution

The `sync_rag.py` tool is invoked as part of the lab-runner toolchain. It can be run with a `reset=True` flag for a full rebuild, or without it for incremental updates. The tool resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` on the lab-runner for human-readable logging.

### Data Flow Summary

1. `sync_rag.py` collects files from homelab-iac, lab-runner, and OtterWiki.
2. Documents are redacted, hashed, and diffed against the local cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. Deleted documents are removed from the collection.
6. At query time, the Raphael assistant sends search requests to the `/search` endpoint, which returns semantically relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **TLA** | Three-Letter Acronym — shorthand formed from the initial letters of a phrase. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Qdrant** | An open-source vector database optimised for storing and

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:09 PM EST.*
