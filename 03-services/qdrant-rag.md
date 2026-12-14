# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a special prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag (defaults to `False`). When `reset` is `True`, the collection is wiped before re-indexing.
- **`SearchReq`** — used for semantic search queries against the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

**File filtering rules:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Explicitly skipped files:** `inventory.json`, `static/sw.js`

All document text is passed through `redact_text()` before indexing to strip secrets.

**Incremental sync logic:** Each document is keyed by its source and path. A SHA-256 hash (truncated to 16 characters) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous keys against current keys and removed from the collection. A full `reset` rebuilds everything from scratch.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed to the network. Only raphael-rag's port 8002 is reachable from other lab nodes.

### Deployment Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles deployment to the Orin host. A migration playbook **`migrate-tier0-to-orin-nano.yml`** also contains raphael-rag setup logic, templating the Qdrant port and RAG root path via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Runtime Dependencies

- **Python libraries:** `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model file:** `BAAI/bge-small-en-v1.5` (downloaded and cached by `fastembed` on first run)
- **Qdrant server:** must be running and listening on port 6333 before raphael-rag starts

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It accepts a `reset` keyword argument — pass `reset=True` for a full rebuild, or omit it for incremental sync. The tool resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable logging.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a database, improving answer accuracy by grounding responses in real data. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Embedding** | A numerical vector (list of floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dimension vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies like PyTorch. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's HTTP API. |
| **Pydantic** | A Python data validation library used to define and validate request/response models in FastAPI. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing content hashes rather than timestamps. |
| **Sidecar** | A companion service that runs alongside another service (here, alongside the Raphael assistant) to provide a specific capability. |
| **Ansible playbook

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:13 PM EST.*
