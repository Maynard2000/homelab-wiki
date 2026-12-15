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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries for better retrieval accuracy.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset: bool` flag allows a full re-index. The `/search` endpoint accepts a `SearchReq` with a query string and returns the most relevant chunks.

### Document Sources & Sync Pipeline

`sync_rag.py` orchestrates incremental indexing from three sources:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to wiki host |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks file content; only changed or new files are pushed to the `/index` endpoint. Deleted files are detected and removed from the Qdrant collection via `FilterSelector`.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin node, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}`. The playbook also handles the migration path from older hosts — see **`migrate-tier0-to-orin-nano.yml`** — which re-templates the RAG server configuration for the Orin Nano environment.

### Running the Sync

The sync tool is invoked as a Raphael tool (`TOOL_NAME = "sync_rag"`). It can be called with `reset=True` for a full rebuild or left at default for incremental updates. The tool resolves the RAG node label from `inventory.json` for logging purposes and posts the document batch to `{RAG_URL}/index`.

### Startup Flow

1. `server.py` sets `FASTEMBED_CACHE_PATH` to `/opt/raphael-rag/cache`.
2. The `TextEmbedding` model (`BAAI/bge-small-en-v1.5`) is loaded at import time.
3. `ensure_collection()` runs at startup, creating `homelab_knowledge` if absent.
4. The FastAPI app begins serving on port 8002.
5. `sync_rag.py` (triggered manually or by the assistant) pushes documents.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **TLD** | Top-Level Domain (e.g., `.home`, `.com`). |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's HTTP endpoints. |
| **Qdrant** | An open-source vector similarity search engine used to store and query document embeddings. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 = identical direction, 1 = orthogonal. |
| **SHA-256** | A cryptographic hash function used here to detect file changes by comparing content digests. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (e.g., Ansible YAML). |
| **SSH** | Secure Shell — encrypted remote login protocol used to fetch wiki documents. |
| **OtterWiki** | A lightweight wiki engine used as the homelab's documentation store (`wiki.home`). |
| **`fastembed`** |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:35 PM EST.*
