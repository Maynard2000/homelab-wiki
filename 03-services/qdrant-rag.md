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

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints & Request Models

The FastAPI app (`server.py`) exposes two primary endpoints:

- **`/index`** — accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic queries against the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and are removed from the collection.

The `RAG_URL` is resolved from `config.py` (defaulting to `http://agx-orin.home:8002`), and the sync tool resolves the RAG node's hostname from `inventory.json` for logging purposes.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only, ensuring it is not reachable from outside the Orin host. raphael-rag is accessible on port 8002 for the sync pipeline and any client that needs to query the knowledge base.

### Playbooks

The `deploy-orin-rag.yml` playbook handles deployment of raphael-rag to the Orin host. The `migrate-tier0-to-orin-nano.yml` playbook contains a template version of the server code that parameterizes the Qdrant port via `{{ qdrant_port }}` and the RAG root via `{{ rag_root }}`, allowing flexible deployment paths during migration.

### Sync Invocation

The sync tool is invoked with an optional `reset` flag. A full reset clears the hash cache and re-indexes all documents from scratch. An incremental run (the default) only pushes changed or new files and removes stale entries. The tool uses `urllib.request` to POST to the `/index` endpoint, keeping dependencies minimal.

### Data Flow Summary

1. `sync_rag.py` collects docs from homelab-iac, lab-runner, and OtterWiki.
2. Text is redacted, hashed, and diffed against the local cache.
3. Changed/new docs are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via `fastembed`.
5. Vectors are upserted into the `homelab_knowledge` collection in Qdrant.
6. Deleted documents are removed from the collection via filter-based deletion.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the server for raphael-rag. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used to detect file changes. |
| **SSH** | Secure Shell — a protocol for remote command execution, used to fetch wiki documents. |
| **BGE** | BAAI General Embeddings — a family of embedding models by the Beijing Academy of AI. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **Vector embedding** | A numerical representation (here, 384 floats) of text that captures semantic meaning for similarity search. |
| **Sidecar** | A companion service deployed alongside

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:59 AM EST.*
