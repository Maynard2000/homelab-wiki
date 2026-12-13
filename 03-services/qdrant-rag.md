# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix (`"Represent this sentence for searching relevant passages: "`) is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI server exposes two primary endpoints:

- **`/index`** — accepts a JSON payload of `DocItem` objects (each with `source`, `path`, `text` fields) plus an optional `reset` flag. When `reset` is true, the collection is cleared before indexing.
- **`/search`** — accepts a `SearchReq` payload and returns semantically matching documents from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

The sync process works as follows:

1. **Collect** — walks each repository, skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Also skips `inventory.json` and `static/sw.js` specifically.
2. **Redact** — passes all text through `redact_text()` to strip secrets before indexing.
3. **Hash** — computes a SHA-256 digest (first 16 hex chars) of each document's text. Compares against a local hash cache at `~/.cache/raphael_rag_hashes.json`.
4. **Diff** — only documents with changed hashes (or all documents on `--reset`) are sent to the `/index` endpoint. Deleted documents (present in the old hash cache but absent from the current scan) are also tracked for removal.
5. **Push** — sends the changed documents as a JSON payload to `RAG_URL/index`.

Wiki documents are fetched via SSH from the `WIKI_HOST` (defaults to the Orin Nano at `192.168.1.116`), running a Python one-liner that reads all `.md` files from the OtterWiki repository directory.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port | Protocol |
|---|---|---|---|
| Qdrant | `orin` (`192.168.1.128`) | 6333 | HTTP (localhost only) |
| raphael-rag | `orin` (`192.168.1.128`) | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed to the network. raphael-rag is reachable on the LAN at port 8002.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`. This is the URL that `sync_rag.py` uses to reach the `/index` endpoint. The `WIKI_HOST` variable (defaulting to `ORIN_NANO_HOST` / `192.168.1.116`) controls where wiki documents are fetched from via SSH.

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port. A separate `migrate-tier0-to-orin-nano.yml` playbook handles migration scenarios, also templating the raphael-rag server code with the same structure.

### Key Dependencies

- **FastAPI** — web framework for the sidecar API
- **fastembed** — Python library wrapping the BGE embedding model
- **qdrant-client** — Python client for Qdrant operations
- **pydantic** — request/response model validation

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on its training data. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Qdrant** | The specific open-source vector database used here. It stores embeddings and supports filtered similarity search. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A value of 0 means identical direction (maximum similarity). |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for running embedding

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:07 AM EST.*
