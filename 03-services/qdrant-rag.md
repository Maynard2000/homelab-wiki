# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text` fields) plus an optional `reset` flag. When `reset` is true, the entire collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` payload for semantic queries against the indexed documents.

### Document Sources & Sync Pipeline

`sync_rag.py` orchestrates incremental indexing from three sources:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded.

Each document's text is passed through `redact_text()` before indexing to strip sensitive content. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks document digests so only changed or new files are re-indexed. Deleted documents are detected by comparing previous hashes against the current set and removed from the Qdrant collection via `FilterSelector`.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for SSH doc pull |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki sync |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| raphael-rag API | 8002 | HTTP |
| Qdrant | 6333 | HTTP (localhost only) |

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. The playbook also handles the initial setup of the raphael-rag environment.

A migration playbook, **`migrate-tier0-to-orin-nano.yml`**, contains a similar templated `server.py` and was used during the migration of services to the Orin Nano tier.

### Running the Sync

The sync tool is invoked as a lab-runner tool named `sync_rag`. It can be called with a `reset=True` flag for a full rebuild or without arguments for an incremental update. The tool resolves the RAG node label from `inventory.json` for logging purposes, then POSTs the batch of changed documents to `{RAG_URL}/index`.

### Dependencies

raphael-rag requires:

- **FastAPI** — web framework for the API
- **fastembed** — embedding model runtime (downloads BAAI/bge-small-en-v1.5 on first use)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response model validation

Qdrant itself runs as a standalone service on the Orin host, listening on port 6333. The raphael-rag application connects to it via `QdrantClient(url="http://localhost:6333")` at startup.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used here to pull wiki documents. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used to detect file changes. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its speed and automatic docs. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **qdrant-client** | The official Python SDK for interacting with a Qdrant vector database instance. |
| **Pydantic** | A Python data validation library used to define and validate API request/response schemas. |
| **Sidecar** | A companion service deployed alongside a main application to extend its capabilities. |
| **Vector embedding** | A numerical representation (array

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:53 PM EST.*
