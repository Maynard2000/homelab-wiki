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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded. All document text is passed through a `redact_text` function before indexing to strip sensitive content.

### Incremental Sync & Hash Cache

To avoid re-embedding unchanged files, `sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Each document's text is hashed (first 16 hex characters), and only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted files are detected by comparing the current key set against the previous hash cache, and stale entries are removed from Qdrant. A `reset` flag forces a full re-index.

### Wiki Collection

OtterWiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, which defaults to `orin-nano.home`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for all `.md` files, returns them as JSON, and indexes them under the source label `otterwiki`.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | network |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` is `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI sidecar to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — includes a templated version of the RAG server that parameterizes the Qdrant port (`{{ qdrant_port }}`) and root path (`{{ rag_root }}`), used during tier migration.

### Dependencies

The raphael-rag server requires:

- **FastAPI** — web framework
- **fastembed** — embedding model runtime
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response models

The sync pipeline (`sync_rag.py`) depends on `config.py` for `RAG_URL` and `WIKI_HOST`, and on the lab-runner's `_exec` module for `redact_text` and `run_ssh`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Qdrant** | The specific vector database used here — an open-source vector similarity search engine. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. |
| **FastEmbed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect file changes. |
| **SSH** | Secure Shell — a protocol for remote command execution over an encrypted connection. |
| **Ansible playbook** | A YAML file defining automated tasks for provisioning or configuring systems. |
| **OtterWiki** | A lightweight wiki engine used as the homelab's documentation store. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:10 AM EST.*
