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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

The collection is created on first startup if it does not already exist (`ensure_collection()`).

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (fields: `source`, `path`, `text`) and an optional `reset` flag. Each document is embedded and upserted into Qdrant as a `PointStruct`.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-k most similar vectors from the collection.

### Document Sources (sync_rag.py)

The sync tool collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files (`inventory.json`, `static/sw.js`) are excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

`sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. On each run it:

1. Collects all documents from the three sources.
2. Computes a 16-character hex digest for each document's text.
3. Compares against the previous hash cache — only **new or changed** documents are sent to `/index`.
4. Detects **deleted** files (keys present in old cache but absent from current collection) and removes them from Qdrant.
5. Writes the updated hash cache.

A `reset=True` flag forces a full re-index, clearing all existing points first.

## Deployment & Wiring

### Ports & URLs

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services to Orin Nano; includes templated raphael-rag server code with `{{ rag_root }}` and `{{ qdrant_port }}` variables, indicating the RAG stack can be relocated to Orin Nano if needed.

### Running the Sync

The sync tool is invoked as a lab-runner tool (`TOOL_NAME = "sync_rag"`). It is callable with `run(reset=False)` and returns a status string. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

Wiki documents are fetched via SSH (`run_ssh`) to the `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Key Dependencies

- **Python**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **External**: Qdrant server (port 6333), SSH access to wiki host
- **Environment**: `.env` file loaded via `python-dotenv` for host/port overrides

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **BGE** | BAAI General Embeddings — a family of open-source text embedding models from the Beijing Academy of Artificial Intelligence. |
| **FastAPI** | A modern, high-performance Python web framework for building APIs, with automatic validation and docs. |
| **SHA-256** | A cryptographic hash function producing a 256-bit (64 hex character) fingerprint; used here to detect file changes. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used here to fetch wiki documents. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation made from the initial letters of a phrase (e.g., RAG, API). |
| **Vector** | A list of numbers (here, 384 floats) that numerically represents the semantic meaning of a text chunk. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Upsert** | A combination of "update" and

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:22 AM EST.*
