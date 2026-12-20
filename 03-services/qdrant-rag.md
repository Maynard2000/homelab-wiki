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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended asymmetric encoding strategy.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Data Models

The FastAPI app defines three Pydantic models:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — a query string for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which files have changed since the last sync, so only new or modified documents are pushed. Deleted files are detected and removed from the Qdrant index via `FilterSelector` conditions.

Wiki documents are collected by SSH-ing into the wiki host and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when posting index requests.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook ensures the FastAPI app, Qdrant client, and fastembed dependencies are configured correctly on the target node.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag configuration, reflecting a migration path from the Orin Nano to the Orin host. Both playbooks use the same collection name and model, ensuring consistency across the migration.

### Operational Flow

1. **Deploy**: Run `deploy-orin-rag.yml` to push `server.py` to Orin and start the FastAPI service on port 8002.
2. **Sync**: Execute `sync_rag.py` from lab-runner. It collects docs, diffs against the hash cache, and POSTs changed documents to `http://agx-orin.home:8002/index`.
3. **Query**: The Raphael assistant sends search queries to the `/search` endpoint, which embeds the query with the BGE prefix, performs a cosine similarity search against Qdrant, and returns matching document chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI Intelligence, designed for strong retrieval performance. |
| **Cosine (distance)** | A similarity metric measuring the angle between two vectors; values range from −1 to 1, with 1 meaning identical direction. |
| **FastAPI** | A modern Python web framework for building APIs, chosen here for its speed and automatic documentation. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without needing a GPU or heavy frameworks. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect file changes efficiently. |
| **Sidecar** | A companion service that runs alongside another application, extending its capabilities without modifying the main app. |
| **Vector** | A list of numbers (here, 384 floats) that numerically represents the semantic meaning of a text chunk. |
| **Vector similarity search** | Finding the documents whose vectors are closest (most semantically similar) to a query vector. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:48 AM EST.*
