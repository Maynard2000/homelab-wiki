# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is a BGE-specific convention that improves retrieval quality.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at startup and creates the collection only if it doesn't already exist.

### API Request Models

raphael-rag exposes Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus an optional `reset` flag (defaults to `False`). When `reset` is `True`, the entire collection is wiped before re-indexing.
- **`SearchReq`** — carries the query string for semantic search.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is hashed with SHA-256 (truncated to 16 hex characters). Hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing the previous hash set against the current one and are removed from the Qdrant collection via `FilterSelector`. A `--reset` flag forces a full rebuild.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The deploy playbook `deploy-orin-rag.yml` in the `homelab-iac` repository handles provisioning. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also templates the raphael-rag server code, parameterizing the Qdrant port via `{{ qdrant_port }}`.

### Sync Pipeline

The `sync_rag.py` tool is invoked from the lab-runner. It:

1. Collects documents from all three sources (local repos + remote wiki via SSH).
2. Compares SHA-256 hashes against the cached state.
3. POSTs changed/new documents to `{RAG_URL}/index`.
4. Removes stale entries from Qdrant.
5. Updates the hash cache file.

The wiki collection step SSHes into the `WIKI_HOST` (defaults to `orin-nano.home`) and runs a Python one-liner to gather all `.md` files from the OtterWiki repository, returning them as JSON over stdout.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a knowledge base before answering, reducing hallucinations. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is a compact English model producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes. |
| **Sidecar** | A companion service running alongside another service (here, Qdrant) to add functionality without modifying it. |
| **Playbook** | An Ansible YAML file defining automated deployment or configuration steps. |
| **SSH** | Secure Shell — encrypted remote terminal access used to fetch wiki documents. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:04 AM EST.*
