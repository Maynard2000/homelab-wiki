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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a special prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval accuracy.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines these request/response schemas:

- **`DocItem`** — `source` (str), `path` (str), `text` (str)
- **`IndexReq`** — `docs: List[DocItem]`, `reset: bool = False`
- **`SearchReq`** — query text and result count

### Sync Pipeline (`sync_rag.py`)

The sync tool runs from the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` | Local filesystem scan |
| `lab-runner` | Local filesystem scan |
| `otterwiki` | SSH to `WIKI_HOST`, read `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All file content passes through `redact_text()` before indexing, stripping secrets.
- **Incremental sync:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed.
- **Deletion tracking:** Files present in the previous hash cache but absent from the current scan are reported as `deleted_items` and removed from the Qdrant collection.
- **Reset mode:** Passing `reset=True` clears the collection and re-indexes everything.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin host |

### Environment Variables

From `config.py`:

```
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

Where `ORIN_HOST` defaults to `agx-orin.home`. The `WIKI_HOST` variable (used by `sync_rag.py` to fetch OtterWiki content) defaults to `ORIN_NANO_HOST` (`orin-nano.home`).

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI sidecar to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Contains the raphael-rag server definition as a template, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache root via `{{ rag_root }}`. This playbook was used during the migration of tier-0 services to the Orin Nano.

### Startup Flow

1. `server.py` sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. Instantiates `TextEmbedding` with `BAAI/bge-small-en-v1.5`.
3. Connects to Qdrant at `http://localhost:6333`.
4. Calls `ensure_collection()` — creates `homelab_knowledge` if missing.
5. FastAPI app starts serving on port 8002.

### Typical Sync Invocation

The `sync_rag.py` `run()` function:

1. Collects docs from all three sources.
2. Compares SHA-256 digests against the hash cache.
3. POSTs changed/new docs to `{RAG_URL}/index`.
4. POSTs deletions for removed files.
5. Writes updated hash cache to disk.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores high-dimensional embeddings and returns the most similar items to a query vector. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more similar. Used here instead of Euclidean distance for text embeddings. |
| **FastAPI** | A modern Python web framework for building APIs. Used here to expose the `/index` and `/search` endpoints. |
| **Fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. Wraps ONNX-optimized models. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant (384 dims). |
| **Sidecar** | A companion service that runs alongside a primary application, providing supporting functionality (here, RAG for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function. Used here to detect file

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:21 PM EST.*
