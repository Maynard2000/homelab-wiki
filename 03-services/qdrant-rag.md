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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The collection is auto-created by the `ensure_collection()` function at app startup if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag to wipe and rebuild the entire collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` files only |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (truncated to 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets and sensitive data.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection**: Documents that existed in the previous hash cache but are no longer present in the source repos are identified and removed from the Qdrant index.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` (resolved from `WIKI_HOST`, which defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant DB | `agx-orin.home` | 6333 | HTTP (localhost) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

Qdrant is only reachable from Orin itself — raphael-rag connects via `http://localhost:6333`. The raphael-rag API on port 8002 is accessible across the network for the sync pipeline and assistant tooling.

### Environment Variables

From `config.py`:

- `ORIN_HOST` — defaults to `agx-orin.home`
- `RAG_URL` — defaults to `http://{ORIN_HOST}:8002`
- `WIKI_HOST` — defaults to `ORIN_NANO_HOST` (`orin-nano.home`)

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services, including RAG components, to the Orin Nano. This playbook templates the Qdrant port and RAG root path, allowing flexible deployment targets.

The playbook templates the server code with Jinja2 variables (`{{ rag_root }}`, `{{ qdrant_port }}`), making the deployment portable across hosts.

### Running the Sync

The sync is invoked as a tool by the Raphael assistant or manually. It can be run with `reset=True` to force a full re-index (clearing the collection and rebuilding from scratch), or without flags for incremental updates. The tool returns a summary string describing how many documents were indexed, skipped, or deleted.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search rather than exact-match lookups. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic request validation and documentation. |
| **Fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy ML frameworks. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **SHA-256** | A cryptographic hash function. Used here to fingerprint document content so only changed files are re-indexed. |
| **Sidecar** | A companion service running alongside

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:56 AM EST.*
