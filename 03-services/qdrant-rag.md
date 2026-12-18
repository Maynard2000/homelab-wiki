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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration uses **cosine distance** for similarity scoring:

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at app startup and creates the collection if it doesn't already exist.

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns the most similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets. A SHA-256 hash (truncated to 16 hex characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but missing from the current scan) are also tracked for removal.

A `reset` flag forces a full re-index, clearing the collection first.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` uses to reach the `/index` endpoint.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting the `qdrant_port` variable and the `rag_root` path. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, reflecting the service's evolution from Orin Nano to the full Orin.

### Dependencies

raphael-rag requires:

- **fastembed** — lightweight embedding library (no PyTorch dependency)
- **qdrant-client** — Python client for Qdrant
- **FastAPI** + **Pydantic** — API framework and data validation

The service runs as a standalone FastAPI application on the Orin host, with Qdrant running alongside it on the same machine.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for raphael-rag's async-friendly, type-safe design. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower = more similar. |
| **Embedding** | A fixed-length numerical vector representation of text, enabling semantic comparison. Here, 384 floats per document. |
| **Sidecar** | A companion service running alongside another service (here, alongside the Raphael assistant) to provide a specialized capability. |
| **SHA-256** | A cryptographic hash function. Used here to detect document changes between sync runs without comparing full text. |
| **Upsert** | A database operation that inserts a new record or updates an existing one — used when indexing documents into Qdrant. |
| **Qdrant** | An open-source vector database optimized for similarity search, running locally on Orin at port 6333. |
| **OtterWiki** | A lightweight wiki application (`wiki.home`) whose Markdown pages are one of the three document sources for the RAG index. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:56 AM EST.*
