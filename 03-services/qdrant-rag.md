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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection if it doesn't already exist.

### API Models (Pydantic)

| Model | Fields | Purpose |
|---|---|---|
| `DocItem` | `source`, `path`, `text` | Single document payload |
| `IndexReq` | `docs: List[DocItem]`, `reset: bool` | Batch index request |
| `SearchReq` | query text + filters | Semantic search request |

### Document Sources

`sync_rag.py` collects from three origins:

1. **homelab-iac** — all `.md`, `.yaml`, `.yml`, `.py` files under `~/homelab-iac`
2. **lab-runner** — same extensions under `~/lab-runner`
3. **OtterWiki** — all `.md` files from `/opt/otterwiki/app-data/repository`, fetched via SSH to `WIKI_HOST`

Files in `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories are skipped. The files `inventory.json` and `static/sw.js` are explicitly excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by `source + path`. A SHA-256 digest (first 16 hex chars) is computed and compared against a local cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose digest has changed (or all documents on `reset=True`) are sent to the `/index` endpoint. Stale keys — documents that exist in the previous hash cache but no longer appear in the collected set — are identified and sent as deletions to Qdrant.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `agx-orin.home` | 6333 | HTTP (localhost only) |
| raphael-rag | `agx-orin.home` | 8002 | HTTP |

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services; includes raphael-rag server code templated with `{{ rag_root }}` and `{{ qdrant_port }}` variables, allowing the Qdrant connection URL to be parameterised during migration.

### Sync Execution

`sync_rag.py` is invoked as a tool (`TOOL_NAME = "sync_rag"`) from the lab-runner. It accepts a `reset` flag for full re-index. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

The sync runs on the lab-runner node and communicates with raphael-rag over the network. Wiki documents are fetched via SSH (`run_ssh`) to the `WIKI_HOST` (defaults to `orin-nano.home`), with a 12-second timeout and 4-second connect timeout.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM first searches a knowledge base for relevant documents, then uses those documents as context when generating an answer. |
| **Qdrant** | An open-source vector database optimised for storing and searching high-dimensional embeddings. |
| **Embedding** | A numerical vector (list of floats) that represents the semantic meaning of a piece of text. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without needing a GPU or heavy ML framework. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dimension vectors. |
| **Sidecar** | A companion service that runs alongside

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:51 AM EST.*
