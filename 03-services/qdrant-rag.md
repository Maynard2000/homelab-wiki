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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary endpoints with Pydantic request models:

- **`/index`** — accepts an `IndexReq` containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.
- **`/search`** — accepts a `SearchReq` for semantic queries against the indexed documents.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which documents have changed, so only new or modified files are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and removed from the collection.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when pushing documents.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag FastAPI application on the Orin host, including the Qdrant client configuration. The playbook templates the Qdrant connection URL using a `{{ qdrant_port }}` variable, allowing flexibility across environments.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag server code, indicating a migration path or variant deployment targeting the Orin Nano. In that variant, the Qdrant URL is templated as `http://localhost:{{ qdrant_port }}` and the FastAPI app title references "Orin Nano" specifically.

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via `fastembed`.
4. Embeddings are upserted into the `homelab_knowledge` collection in Qdrant on `localhost:6333`.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with the BGE prefix) and performs a cosine similarity search in Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar. |
| **Embedding** | A fixed-size numerical vector representation of text, capturing semantic meaning. |
| **fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies. |
| **Pydantic** | A Python data validation library used to define and validate API request/response models. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the raphael-rag server. |
| **Sidecar** | A companion service deployed alongside a primary service to extend its capabilities. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **Qdrant** | An open-source vector database optimized for similarity search on embedding vectors. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:37 PM EST.*
