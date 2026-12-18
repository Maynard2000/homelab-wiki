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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors stored in Qdrant with cosine distance. The model cache lives at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries for better retrieval quality.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot. Its vector configuration:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body with a `docs` array (each item has `source`, `path`, `text`) and an optional `reset` flag that wipes the collection before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on **lab-runner** and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | `wiki.home` via SSH | `.md` files in `/opt/otterwiki/app-data/repository` |

Key behaviours:

- **Incremental hashing**: Each document is SHA-256 hashed (first 16 hex chars). A local cache at `~/.cache/raphael_rag_hashes.json` tracks previous digests. Only new or changed documents are sent to `/index`.
- **Deletion detection**: Documents present in the hash cache but absent from the current scan are reported as stale and removed from the Qdrant collection.
- **Redaction**: All text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki content is fetched over SSH from `WIKI_HOST` (defaults to `orin-nano.home`) by running a Python one-liner that walks the repository directory and outputs JSON.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname/IP |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable on the LAN for the sync pipeline and assistant queries.

### Ansible Playbooks

The deployment playbook `deploy-orin-rag.yml` (in `homelab-iac/playbooks/`) provisions raphael-rag on the Orin host. It templates the `server.py` file with the correct `qdrant_port` variable and sets up the FastAPI application. A migration playbook `migrate-tier0-to-orin-nano.yml` also contains the raphael-rag server template, reflecting a prior architecture where the service ran on Orin Nano before being consolidated onto the full Orin.

### Service Lifecycle

raphael-rag runs as a FastAPI application (typically under a systemd unit or process manager on Orin). On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists in Qdrant and creates it if missing. The embedder model is loaded once at module level and reused for all requests.

### Sync Invocation

The sync pipeline is invoked as a tool call (`TOOL_NAME = "sync_rag"`) from the lab-runner assistant. It can be run with `reset=True` for a full rebuild or left in incremental mode for periodic updates. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a knowledge base before answering, reducing hallucination. |
| **Qdrant** | An open-source vector database optimised for storing and searching high-dimensional embeddings. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **fastembed** | A lightweight Python library that runs embedding models locally without heavy dependencies like PyTorch. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the compact English variant. |
| **Embedding** | A numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more similar meaning. |
| **Sidecar** | A helper service running alongside a

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:50 PM EST.*
