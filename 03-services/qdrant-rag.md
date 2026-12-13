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
└──────────┼───────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors with **cosine** distance similarity. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, with `VectorParams(size=384, distance=Distance.COSINE)`.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a composite key (source + path). A SHA-256 digest (truncated to 16 hex characters) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest has changed — or that are new — are sent to the `/index` endpoint. Deleted files are detected by comparing the previous hash set against the current one and issuing filter-based deletions in Qdrant. A `reset=True` flag forces a full re-index.

### Wiki Collection

OtterWiki documents are fetched over SSH from the wiki host (defaults to `ORIN_NANO_HOST`, i.e., `192.168.1.116`). A remote Python one-liner walks the repository directory, reads all `.md` files, and returns them as JSON. This avoids needing a local clone of the wiki repo.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | 0.0.0.0 |

### Ansible Playbooks

Two playbooks manage deployment on Orin:

- **`deploy-orin-rag.yml`** — the primary deployment playbook that provisions raphael-rag and Qdrant on the Orin Nano (now Orin) host.
- **`migrate-tier0-to-orin-nano.yml`** — a migration playbook that also templates the raphael-rag server code, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}`.

Both playbooks embed the FastAPI server code as a Jinja2-templated file, ensuring the server definition stays in version control alongside infrastructure configuration.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`, pointing at the Orin host. The `WIKI_HOST` defaults to `ORIN_NANO_HOST` (`192.168.1.116`), which is where the OtterWiki repository lives for SSH-based document collection.

### Running sync_rag.py

The sync tool is invoked as a lab-runner tool (`TOOL_NAME = "sync_rag"`). It can be called with `reset=False` for incremental updates or `reset=True` for a full rebuild. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's HTTP server. |
| **Qdrant** | An open-source vector similarity search engine used to store and query document embeddings. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity search. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower distance means more similar content. |
| **SHA-256** | A cryptographic hash function used here to detect file changes by comparing content digests. |
| **Sidecar** | A companion service deployed alongside another service (here, alongside the Raphael assistant) to provide supplementary functionality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:56 PM EST.*
