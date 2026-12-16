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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic request schemas:

- **`IndexReq`** — accepts a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.
- **`SearchReq`** — accepts a query string for semantic lookup against the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) enables incremental updates — only new or changed files are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and removed from the collection.

The `RAG_URL` is resolved from `config.py` (default: `http://agx-orin.home:8002`), and the sync tool resolves the RAG node's hostname from `inventory.json` for logging purposes.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner and other homelab nodes.

### Playbooks

The **`deploy-orin-rag.yml`** playbook deploys raphael-rag to the Orin host. It templates the server code with the correct Qdrant port (`{{ qdrant_port }}`) and RAG root path (`{{ rag_root }}`). The **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar template, reflecting a migration path for the RAG workload.

### Data Flow

1. `sync_rag.py` collects and hashes documents from all three sources.
2. Changed documents are POSTed to `http://{ORIN_HOST}:8002/index`.
3. raphael-rag embeds each document using `fastembed` (BAAI/bge-small-en-v1.5).
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query and performs a cosine similarity search against Qdrant, returning relevant document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector database designed for similarity search on embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI Intelligence. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; smaller values mean more similar content. |
| **SHA-256** | A cryptographic hash function used here to detect file changes between sync runs. |
| **Sidecar** | A companion service deployed alongside another service (here, alongside the Raphael assistant). |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Pydantic** | A Python data validation library used to define and validate API request/response models. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, enabling cross-platform inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:11 PM EST.*
