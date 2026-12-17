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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries for improved retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`, and redacts sensitive text before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks file digests so only changed or new files are re-indexed. Deleted files are detected by comparing previous hashes against the current set and removed from the Qdrant collection via `FilterSelector`.

The `RAG_URL` is resolved from `config.py`, defaulting to `http://agx-orin.home:8002`. The sync tool also resolves a human-readable node label from `inventory.json` for logging purposes.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag FastAPI application on the Orin host. The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag configuration templates, indicating a migration path or historical deployment on the Orin Nano. Both playbooks template the `qdrant_port` variable and the `rag_root` path for the cache directory.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |

### Data Flow Summary

1. `sync_rag.py` collects and hashes documents from repos and wiki.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via fastembed.
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection on localhost:6333.
5. At query time, the Raphael assistant sends a search request to `/search`, which returns relevant passages for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic docs and validation. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes efficiently. |
| **Sidecar** | A companion service deployed alongside a main application to handle a specific concern (here, RAG). |
| **Upsert** | A database operation that inserts a record if it doesn't exist or updates it if it does. |
| **Playbook** | An Ansible automation script (YAML) that defines steps to configure or deploy software. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used here to pull wiki documents. |
| **Vector embedding** | A numerical representation (list of floats) of text that captures semantic meaning, enabling similarity search. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:36 PM EST.*
