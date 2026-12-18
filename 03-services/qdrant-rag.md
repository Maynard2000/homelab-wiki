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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy (a BGE best practice). The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the entire collection is wiped before re-indexing.
- **`POST /search`** — accepts a `SearchReq` body, embeds the query text, and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | same extensions |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` in repo |

Key behaviours:

- **Incremental hashing**: SHA-256 digests (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose digest changed since the last run are sent to `/index`.
- **Skip rules**: directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Redaction**: all document text passes through `redact_text()` before indexing, stripping secrets.
- **Deletion detection**: stale keys (present in the previous hash cache but absent from the current scan) are identified and removed from the Qdrant collection.
- **Reset mode**: passing `reset=True` forces a full re-index and clears the hash cache.

### Key Environment Variables

| Variable | Default | Purpose |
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

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the lab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Installs the raphael-rag application under a configurable `rag_root` directory.
2. Templates `server.py` with the correct `qdrant_port` variable.
3. Sets up the FastEmbed cache path at `{{ rag_root }}/cache`.
4. Ensures the Qdrant client connects to `http://localhost:{{ qdrant_port }}`.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook contains the same server template, indicating a migration path or historical reference for moving the RAG workload between Orin nodes.

### systemd

The raphael-rag service runs as a systemd unit on Orin, managed by the deployment playbook. It starts the FastAPI app (via uvicorn) on port 8002 and depends on Qdrant being available at localhost:6333.

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable output. The tool can be called with `reset=True` for a full rebuild or without arguments for an incremental update.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **FastEmbed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant used here. |
| **Sidecar** | A companion service

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:51 AM EST.*
