# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app (`server.py`) exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`/search`** — accepts a `SearchReq` body, embeds the query with the BGE prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Key behaviours:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Incremental sync:** SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed are re-indexed.
- **Deletion detection:** Files present in the previous hash cache but absent from the current scan are removed from Qdrant via a `FilterSelector`.
- **Redaction:** All document text passes through `redact_text()` before indexing, stripping secrets.
- **Wiki collection:** Markdown files are fetched from `/opt/otterwiki/app-data/repository` on the wiki host via SSH, using a remote Python one-liner that serialises all `.md` files to JSON.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The `WIKI_HOST` defaults to `orin-nano.home` (the Orin Nano), which is where OtterWiki runs and where `sync_rag.py` SSHes to collect wiki documents.

### Playbooks

Two Ansible playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services; includes raphael-rag server code templating with `{{ rag_root }}` and `{{ qdrant_port }}` variables.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document chunk using `BAAI/bge-small-en-v1.5` via `fastembed`.
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection at `localhost:6333`.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which returns relevant context chunks for LLM prompt augmentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without a GPU server. |
| **Qdrant** | An open-source vector database optimised for similarity search over high-dimensional embeddings. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **SHA-256** | A cryptographic hash function used to detect file changes between sync runs. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **Upsert** | A database operation that inserts a record if it's new or updates it if it already exists. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used to fetch wiki documents. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (e.g., YAML playbooks). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:50 PM EST.*
