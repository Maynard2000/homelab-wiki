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

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns the most similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing to strip secrets.

Incremental sync is achieved through SHA-256 hashing. A hash cache is stored at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current document set, and stale vectors are removed from Qdrant. A `reset` flag forces a full re-index.

The wiki collection step SSHes into the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) and runs a Python one-liner to read all `.md` files from `/opt/otterwiki/app-data/repository`, returning them as JSON.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The Qdrant client inside raphael-rag connects to `http://localhost:6333`, meaning both services must co-reside on the same machine.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The playbook also ensures the FastAPI app is running as a service.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar templated version of the RAG server code, indicating a migration path or historical deployment to the Orin Nano.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |

### Dependencies

- **Python packages**: `fastapi`, `qdrant-client`, `fastembed`, `pydantic`
- **External services**: Qdrant (vector DB), OtterWiki (wiki content source)
- **Infrastructure**: SSH access from lab-runner to wiki host for document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Embedding** | A dense numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its speed and automatic documentation. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **Qdrant** | An open-source vector similarity search engine designed for production use. |
| **Sidecar** | A companion service running alongside another service on the same

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:16 AM EST.*
