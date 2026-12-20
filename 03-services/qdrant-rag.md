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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot. Its vector configuration:

| Setting | Value |
|---|---|
| Collection | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at startup and creates the collection idempotently if it doesn't already exist.

### API Models (Pydantic)

The FastAPI app defines these request schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem`s plus a `reset` boolean (default `False`) to wipe and rebuild the entire index.
- **`SearchReq`** — query text for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` | Local repo scan (`~/homelab-iac`) |
| `lab-runner` | Local repo scan (`~/lab-runner`) |
| `otterwiki` | SSH to wiki host, read `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All file content passes through `redact_text()` before indexing, stripping secrets.
- **Incremental sync:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed. Deleted files are detected by comparing old vs. new hash keys and removed from Qdrant.
- **Reset mode:** Passing `reset=True` clears the entire collection and re-indexes everything.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

From `config.py`:

- `RAG_URL` — defaults to `http://agx-orin.home:8002`
- `ORIN_HOST` — defaults to `agx-orin.home`
- `WIKI_HOST` — defaults to the Orin Nano host (`orin-nano.home`), used for SSH-based wiki document collection

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI sidecar to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Contains RAG service configuration templates using `qdrant_port` as a Jinja2 variable, indicating the Qdrant port is configurable per deployment target.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from all three sources.
2. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, searches Qdrant, and returns semantically relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the most similar vectors to a query. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
| **Sidecar** | A companion service deployed alongside another service, providing supplementary functionality (here, embedding and search for the main Raphael assistant). |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes — if the hash of a file's content changes, it gets re-indexed. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. `ensure_collection()` is idempotent — it only creates the collection if it doesn't exist. |
| **Upsert** | A combination of "update" and "insert" — if the vector already exists, it's updated; if not, it's inserted. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:35 AM EST.*
