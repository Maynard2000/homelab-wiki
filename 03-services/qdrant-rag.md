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

The single collection is named **`homelab_knowledge`**. It is created automatically on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a search query, embeds it, and returns semantically similar chunks from the collection.

### Document Sources

The `sync_rag.py` pipeline collects documents from three origins:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The file `inventory.json` and `static/sw.js` are also skipped. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

To avoid re-embedding unchanged files, `sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources.
2. Computes a 16-character hex digest of each document's text.
3. Compares against the previous hash cache.
4. Sends only new or changed documents to `/index`.
5. Detects deleted files (keys present in the old cache but absent from the current scan) and removes them from the collection.

A `--reset` flag forces a full re-index, clearing the collection and rebuilding from scratch.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The sync tool constructs the index endpoint as `{RAG_URL}/index`.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag FastAPI application on the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`, allowing flexible deployment targets.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It uses `run_ssh()` to pull wiki documents from `WIKI_HOST` (defaulting to `orin-nano.home`) and `urllib.request` to POST indexed documents to the raphael-rag API. The tool is registered with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Key File Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-rag/cache` | fastembed model cache |
| `~/.cache/raphael_rag_hashes.json` | Incremental sync hash store |
| `/opt/otterwiki/app-data/repository` | OtterWiki markdown source |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence (BAAI). |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Vector embedding** | A numerical representation (here, 384 floats) of text that captures semantic meaning, enabling similarity search. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP server for raphael-rag. |
| **fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional vectors. |
| **Sidecar** | A companion service running alongside a main application, providing supplementary functionality (here, search/embedding). |
| **IaC** | Infrastructure

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:54 PM EST.*
