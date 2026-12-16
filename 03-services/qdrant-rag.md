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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

raphael-rag exposes two request schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag. When `reset` is true, the collection is wiped before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (via `redact_text`) before indexing.

Incremental sync is achieved through SHA-256 hashing. A hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Stale documents — those present in the previous hash cache but missing from the current scan — are also tracked for deletion. A full reset (`reset=True`) bypasses the cache entirely.

The wiki collection step SSHes into `WIKI_HOST` (defaults to `orin-nano.home`) and runs a Python one-liner against `/opt/otterwiki/app-data/repository` to gather all `.md` files, returning them as JSON over stdout.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — includes a templated version of the RAG server setup, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`. This playbook was used during the migration of tier-0 services to the Orin Nano.

### Key Dependencies

The server imports from `fastapi`, `pydantic`, `fastembed`, and `qdrant_client`. The sync tool uses only standard library modules (`hashlib`, `json`, `urllib.request`, `pathlib`) plus the lab-runner's internal `config` and `_exec` modules.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in documents retrieved from a knowledge base, reducing hallucination. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Pydantic** | A Python data-validation library; used to define request/response schemas in FastAPI. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Qdrant** | An open-source vector database optimized for similarity search over high-dimensional embeddings. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 1.0 means identical direction. |
| **SHA-256** | A cryptographic hash function; used here to detect file changes between sync runs. |
| **Sidecar** | A companion service running alongside a primary application, extending its capabilities without modifying it. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (e.g., Ansible YAML). |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used to fetch wiki documents. |
| **OtterWiki** | A lightweight, Markdown-based wiki engine used as the homelab's documentation store. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:12 AM EST.*
