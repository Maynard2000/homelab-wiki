# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic similarity queries against the indexed documents.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

It only processes files with extensions `.md`, `.yaml`, `.yml`, and `.py`. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are excluded by name.

Each document's text is **redacted** (via `redact_text`) before indexing, ensuring secrets never enter the vector store. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed are re-indexed — making incremental syncs fast.

Wiki documents are collected by SSHing into the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) and running a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files, returning them as JSON.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin host |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The sync pipeline derives the index endpoint as `{RAG_URL}/index`.

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI app to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — includes raphael-rag setup with templated variables (`{{ rag_root }}`, `{{ qdrant_port }}`), used during tier-0 migration.

### Key Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Qdrant**: running locally on Orin, accessible at `localhost:6333`
- **SSH access**: lab-runner needs SSH access to the wiki host for document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as vectors and finds the nearest matches using distance metrics like cosine similarity. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dimension vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings, wrapping models like BGE with a simple API. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical direction) to 1 (opposite). Lower means more similar. |
| **Sidecar** | A companion service running alongside a main application, providing supplementary functionality (here, RAG capabilities for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes by comparing content hashes. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for raphael-rag due to its async support and automatic documentation. |
| **Pydantic** | A Python data validation library using type hints. Used to define request/response models (`DocItem`, `SearchReq`). |
| **Orin** | NVIDIA Jetson AGX Orin — the edge AI compute module hosting both Qdrant and raphael-rag in the homelab. |
| **lab-runner** | The homelab's automation node that runs sync pipelines, Ansible playbooks, and infrastructure tooling. |
| **OtterWiki** | A lightweight Markdown wiki used as a knowledge source, stored at `/opt/otterwiki/app-data/repository`. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:59 PM EST.*
