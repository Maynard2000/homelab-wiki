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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. When `reset` is true, the existing collection is wiped before re-indexing.
- **`POST /search`** — accepts a search request, embeds the query text, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`, and redacts sensitive content via `redact_text()` before indexing.

Incremental updates are handled by a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing the previous hash set against the current one, and stale vectors are removed from Qdrant.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin host |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The sync pipeline constructs the index endpoint as `{RAG_URL}/index`.

### Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — includes raphael-rag server setup as part of a broader migration, templating the Qdrant port and RAG root path via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Runtime Dependencies

The raphael-rag server requires:

- **Python 3** with `fastapi`, `pydantic`, `fastembed`, and `qdrant-client` packages
- **Qdrant** running locally on port 6333
- **Model cache** at `/opt/raphael-rag/cache` (pre-downloaded or fetched on first run)

The sync pipeline on lab-runner requires SSH access to the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) and local clones of both `homelab-iac` and `lab-runner` repositories.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM prompt to ground its answers in real data. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of open-source text embedding models from the Beijing Academy of AI. |
| **SHA-256** | A cryptographic hash function used to fingerprint document content for change detection. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **Vector embedding** | A numerical representation (here, 384 floats) of text that captures semantic meaning for similarity search. |
| **Ansible playbook** | A YAML file defining automated deployment tasks in the homelab-iac repository. |
| **OtterWiki** | A lightweight wiki engine running on the homelab, serving as one of the knowledge sources for RAG indexing. |
| **`fastembed`** | A Python library providing lightweight, pre-built embedding models without heavy dependencies. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:29 AM EST.*
