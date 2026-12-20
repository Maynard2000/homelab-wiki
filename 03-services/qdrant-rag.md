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

| Setting | Value |
|---|---|
| Model | `BAAI/bge-small-en-v1.5` |
| Vector size | 384 dimensions |
| Distance metric | Cosine |
| Cache path | `/opt/raphael-rag/cache` |

The model is loaded at startup via `fastembed.TextEmbedding`. A special query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The collection is named `homelab_knowledge`. On first boot, `ensure_collection()` checks whether it exists and creates it with 384-dimensional cosine-distance vectors if not. All indexed documents land in this single collection.

### Document Sources & Sync Logic

`sync_rag.py` collects documents from three origins:

| Source | Method | Filter |
|---|---|---|
| `homelab-iac` | Local filesystem walk | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | Local filesystem walk | Same extensions |
| `otterwiki` | SSH to `WIKI_HOST` | `*.md` files only |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Hash-Based Sync

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed over the document text. These hashes are cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed—or that are entirely new—are sent to the `/index` endpoint. Documents that previously existed but are now absent from the filesystem are tracked as deletions and removed from the Qdrant collection. A `--reset` flag forces a full re-index, clearing all prior state.

### API Models (Pydantic)

The FastAPI server defines these request schemas:

- **`DocItem`** — `source` (str), `path` (str), `text` (str)
- **`IndexReq`** — `docs: List[DocItem]`, `reset: bool = False`
- **`SearchReq`** — used for semantic search queries

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| raphael-rag API | 8002 | HTTP |
| Qdrant | 6333 | HTTP (localhost) |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when posting index requests.

### Deployment Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the Qdrant client connection using `{{ qdrant_port }}` and sets the FastEmbed cache path to `{{ rag_root }}/cache`.

### Sync Pipeline Execution

The sync tool is registered as `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."* It runs from the lab-runner node, reading `RAG_URL` and `WIKI_HOST` from the environment. The wiki document collection uses SSH (`run_ssh`) to execute a Python one-liner on the remote OtterWiki host, gathering all `.md` files from `/opt/otterwiki/app-data/repository` and returning them as JSON.

### Startup Sequence

1. Set `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`
2. Instantiate `TextEmbedding` with `BAAI/bge-small-en-v1.5`
3. Connect to Qdrant at `http://localhost:6333`
4. Call `ensure_collection()` to create `homelab_knowledge` if missing
5. Begin serving FastAPI endpoints on port 8002

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM first searches a knowledge base for relevant documents, then uses those results to ground its answer, reducing hallucinations. |
| **Qdrant** | An open-source vector database optimized for storing and querying high-dimensional embeddings with fast approximate nearest-neighbor search. |
| **FastAPI** | A modern Python web framework for building APIs, chosen here for its async support and automatic validation via Pydantic. |
| **BGE** | "BAAI General Embedding" — a family of text embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Preferred for normalized text embeddings. |
| **Embedding** | A fixed-length numerical vector that represents the semantic meaning of a text chunk, enabling similarity comparison. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes without storing full file contents. |
| **Sidecar** | A companion service deployed alongside a primary application (here, alongside the Raphael assistant) to provide a specialized capability.

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:06 PM EST.*
