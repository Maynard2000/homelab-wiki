# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼──────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for asymmetric retrieval.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot if it does not already exist:

| Setting | Value |
|---|---|
| Collection | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional reset) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | SSH to `WIKI_HOST` | `*.md` files |

It skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document's text is redacted (secrets scrubbed) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) enables incremental updates—only new or changed files are pushed. Deleted files are detected and removed from the index.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source |
| `ORIN_HOST` | `agx-orin.home` | Qdrant + RAG host |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Two playbooks handle deployment to the Orin Nano / Orin hosts:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Migrates the RAG stack (including Qdrant) during tier-0 consolidation to the Orin Nano.

Both playbooks template the `server.py` file, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

### Data Flow

1. **sync_rag.py** collects and hashes documents from repos and wiki.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `fastembed` and upserts vectors into Qdrant.
4. At query time, the Raphael assistant sends a search request to `/search`, receives relevant passages, and injects them into the LLM prompt.

### Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant vector database (running on port 6333)
- **Model files**: `BAAI/bge-small-en-v1.5` (auto-downloaded by fastembed on first run)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve accuracy. |
| **TLD** | Top-Level Domain (not used here, but often confused with TLA). |
| **TLA** | Three-Letter Acronym. |
| **API** | Application Programming Interface — a set of endpoints for programmatic access. |
| **HTTP** | HyperText Transfer Protocol — the protocol used for all service communication here. |
| **SHA-256** | Secure Hash Algorithm 256-bit — used to fingerprint document content for change detection. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative code (e.g., YAML playbooks). |
| **SSH** | Secure Shell — encrypted remote access protocol used to fetch wiki documents. |
| **JSON** | JavaScript Object Notation — the data format for API request/response bodies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical direction. |
| **Embedding** | A fixed-size numerical vector representing the semantic meaning of a text chunk. |
| **Sidecar** | A companion service running alongside another service on the same host. |
| **FastAPI** | A modern Python web framework for building APIs. |
| **Pydantic** | A Python data validation library used to define request/response models. |
| **fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies. |
| **qdrant-client** | The official Python client library for interacting with a Qdrant vector database. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vectors (embeddings). |
| **Upsert** | Update or insert — add a record if new, replace it if it already exists

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:13 AM EST.*
