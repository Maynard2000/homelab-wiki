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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This model produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. On reset, the collection is cleared before re-indexing.
- **`/search`** — accepts a `SearchReq` payload and returns semantically matching documents from the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources.
2. Computes a 16-character hex digest for each document's text.
3. Compares against the previous hash cache — only documents with changed or new digests are sent to `/index`.
4. Detects stale keys (documents that no longer exist) and removes them from the Qdrant collection.
5. Writes the updated hash cache.

A `--reset` flag forces a full re-index, clearing the collection and ignoring the hash cache.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The Qdrant client inside `server.py` connects to `http://localhost:6333`, keeping vector traffic local to the Orin host.

### Playbooks

Two Ansible playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG) to the Orin Nano. This playbook templates the `server.py` content, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`, then POSTs the batch of changed documents to `{RAG_URL}/index`. Wiki documents are fetched via SSH to `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the raphael-rag sidecar. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the closest matches by distance metric. |
| **BGE** | BAAI General Embedding — a family of embedding models by the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from 0 (identical) to 1 (opposite); lower means more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here (truncated to 16 hex chars) to detect document changes between sync runs. |
| **SSH** | Secure Shell — a protocol for remote command execution over an encrypted connection, used to fetch OtterWiki documents. |
| **Ansible playbook** | A YAML file defining automated tasks for provisioning and configuring systems, used here to deploy raphael-rag. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:27 AM EST.*
