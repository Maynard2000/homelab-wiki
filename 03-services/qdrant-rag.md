# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first boot if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — accepts a search request, embeds the query using the BGE model with the query prefix, and returns semantically similar chunks from Qdrant.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location |
|---|---|
| homelab-iac | `~/homelab-iac` (local repo) |
| lab-runner | `~/lab-runner` (local repo) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is keyed by its source and relative path. A SHA-256 digest (truncated to 16 hex characters) is computed from the document text. These hashes are persisted to `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed (or that are new) are sent to the `/index` endpoint. Stale entries — documents that exist in the hash cache but no longer appear in the collected file set — are identified and deleted from the Qdrant collection. A full `--reset` rebuild clears the collection and re-indexes everything.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Two playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct `qdrant_port` variable and sets up the cache directory.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG components) to the Orin Nano. The playbook templates the same FastAPI server code, ensuring the Qdrant client connects to `http://localhost:{{ qdrant_port }}`.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002` where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when posting documents to `/index`. The `WIKI_HOST` variable (defaulting to `orin-nano.home`) controls where the OtterWiki documents are fetched from via SSH.

### Running the Sync

The sync tool is invoked as a lab-runner tool named `sync_rag`. It accepts a `reset` boolean for full rebuilds. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM first searches a knowledge base for relevant context, then uses that context to produce a more accurate answer. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **Embedding** | A numerical vector (list of floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without needing a GPU or heavy ML framework. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. The `bge-small-en-v1.5` variant produces 384-dimension vectors. |
| **Sidecar** | A companion service that runs alongside another service (here, alongside the LLM inference server) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function. Used here to detect when a document's content has changed. |
| **Idempotent sync** | A process that can be run repeatedly without side effects — only changed documents are re-indexed, unchanged ones are skipped. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:50 AM EST.*
