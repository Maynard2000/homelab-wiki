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

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at import time and creates the collection only if it does not already exist.

### API Endpoints & Data Models

raphael-rag exposes a FastAPI app with two primary request models:

| Endpoint | Request Body | Purpose |
|---|---|---|
| `/index` | `IndexReq` | Ingest or reset documents |
| `/search` | `SearchReq` | Semantic similarity query |

`IndexReq` accepts a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag that wipes the collection before re-indexing.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Key behaviours:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All text passes through `redact_text()` before indexing to strip secrets.
- **Incremental hashing:** SHA-256 digests (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose digest changed (or new documents) are sent to `/index`.
- **Deletion detection:** Stale keys (present in the previous hash cache but absent from the current scan) are identified and removed from Qdrant.
- **Wiki collection:** Uses `run_ssh` to execute a remote Python one-liner on `WIKI_HOST` (defaults to `orin-nano.home`), reading all `.md` files from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | Orin |

### Environment Variables (config.py)

| Variable | Default |
|---|---|
| `ORIN_HOST` | `agx-orin.home` |
| `RAG_URL` | `http://{ORIN_HOST}:8002` |
| `WIKI_HOST` | `orin-nano.home` |

### Playbooks

The `deploy-orin-rag.yml` playbook deploys raphael-rag to the Orin Nano (or Orin) host. It templates the server script with the correct `qdrant_port` and `rag_root` variables, ensuring the FastAPI app and Qdrant client are wired to the right endpoints. The `migrate-tier0-to-orin-nano.yml` playbook contains a similar inline server template used during the migration of tier-0 services to the Orin Nano.

### Dependencies

- **Python packages:** `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model file:** `BAAI/bge-small-en-v1.5` (auto-downloaded by fastembed on first run, cached locally)
- **Qdrant:** Must be running and accessible on `localhost:6333` before raphael-rag starts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before answering, reducing hallucinations. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | A cryptographic hash function that produces a fixed-length fingerprint of data; used here to detect file changes. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of AI. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **Vector embedding** | A numerical representation (list of floats) of text that captures semantic meaning, enabling similarity search. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its speed and automatic documentation. |
| **Sidecar** | A companion service that runs alongside another service to extend its capabilities without modifying it. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative config files rather than manual setup. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., RAG, API). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:44 AM EST.*
