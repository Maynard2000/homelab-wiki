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

On startup, raphael-rag calls `ensure_collection()`, which creates the collection `homelab_knowledge` if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-matching chunks from Qdrant.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`, and redacts sensitive text before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks file digests so only changed or new files are re-indexed. Deleted files are detected by comparing previous hashes against the current set and removed from the Qdrant collection via `FilterSelector`.

The `RAG_URL` is resolved from `config.py`, defaulting to `http://{ORIN_HOST}:8002`. The sync tool also resolves a human-readable node label by cross-referencing `inventory.json` on the lab-runner.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct `qdrant_port` variable and sets up the cache directory.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services. It includes the raphael-rag server template with `FASTEMBED_CACHE_PATH` set to `{{ rag_root }}/cache` and the Qdrant client pointed at `http://localhost:{{ qdrant_port }}`.

### Environment Variables

Key variables in `config.py` that wire the RAG stack:

- **`RAG_URL`** — defaults to `http://{ORIN_HOST}:8002`, pointing at the raphael-rag API on Orin.
- **`ORIN_HOST`** — defaults to `agx-orin.home`.
- **`WIKI_HOST`** — defaults to `ORIN_NANO_HOST` (`orin-nano.home`), used by `sync_rag.py` to SSH into the OtterWiki instance and collect markdown documents from `/opt/otterwiki/app-data/repository`.

### Typical Workflow

1. Qdrant starts on Orin, listening on port 6333.
2. raphael-rag starts on Orin, connects to Qdrant at localhost, ensures the `homelab_knowledge` collection exists, and listens on port 8002.
3. The `sync_rag.py` tool runs on lab-runner, collects documents from three sources, hashes them, and POSTs changed documents to `http://agx-orin.home:8002/index`.
4. Raphael's assistant queries the RAG endpoint for semantic search results during conversations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag endpoints. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vector embeddings. |
| **BGE** | BAAI General Embeddings — a family of embedding models by the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dimension vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; lower values mean more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the main assistant). |
| **SHA-256** | A cryptographic hash function used to fingerprint document content so only changes trigger re-indexing. |
| **SSH** | Secure Shell — a protocol for remote command execution, used by `sync_rag.py` to fetch wiki documents. |
| **Playbook** | An Ansible YAML file defining automated deployment or configuration tasks. |
| **Vector embedding

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:43 PM EST.*
