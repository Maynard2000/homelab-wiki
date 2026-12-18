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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| **Dimension** | 384 |
| **Distance metric** | Cosine |
| **Collection name** | `homelab_knowledge` |

The `ensure_collection()` function runs at app startup and creates the collection if it doesn't already exist.

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — Accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — Accepts a query string, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All text passes through `redact_text()` before indexing to strip secrets.
- **Incremental sync:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed.
- **Deletion detection:** Stale keys (present in the previous hash cache but absent from the current scan) are identified and removed from the Qdrant collection.
- **Reset mode:** Passing `reset=True` forces a full re-index, clearing and rebuilding the collection.

Wiki documents are collected by SSHing into the wiki host (`WIKI_HOST`, defaults to `orin-nano.home`) and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin host |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002` where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets for its `/index` calls.

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. The playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server template, indicating the service was migrated to the Orin Nano tier at some point.

### Dependencies

The raphael-rag server requires:

- **FastAPI** — ASGI web framework
- **fastembed** — Lightweight embedding library (wraps [ONNX](/glossary#onnx) models)
- **qdrant-client** — Python client for Qdrant
- **Pydantic** — Request/response model validation

The sync pipeline on lab-runner depends on `config.py` for URL resolution and `_exec.py` for SSH execution and text redaction utilities.

### Data Flow Summary

1. `sync_rag.py` scans repos and wiki for `.md`/`.yaml`/`.py` files.
2. Files are redacted, hashed, and diffed against the local hash cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document chunk using `BAAI/bge-small-en-v1.5` (384-dim).
5. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
6. At query time, the Raphael assistant sends a search request to `/search`, which embeds the query and returns the top-k semantically similar chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, chosen here for its async support and automatic validation via Pydantic. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant producing 384-dimensional vectors. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower = more similar. |
| **Sidecar** | A companion service running alongside a main application, providing auxiliary functionality (here, RAG search) without coupling it into the

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:19 PM EST.*
