# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`agx-orin.home`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://{ORIN_HOST}:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (agx-orin.home)                       │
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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically matching chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Location |
|---|---|
| homelab-iac | `~/homelab-iac` (local) |
| lab-runner | `~/lab-runner` (local) |
| OtterWiki | `wiki.home` via SSH |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (secrets stripped) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks content digests so only changed or new files are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and removed from the collection.

### Key Config Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc sync |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable over the LAN for the sync pipeline and Raphael assistant queries.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag FastAPI application on the Orin node. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`, indicating the service was designed to be portable across nodes.

### Running the Sync

The sync is invoked as a tool call within the lab-runner framework:

```python
from tools.sync_rag import run
run()          # incremental update
run(reset=True)  # full rebuild
```

The `run()` function collects all documents, diffs against the hash cache, and POSTs the changed set to `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG URL hostname against `inventory.json` for human-readable logging.

### Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Qdrant**: must be running and accessible on `localhost:6333`
- **Model cache**: `BAAI/bge-small-en-v1.5` downloaded on first run to `/opt/raphael-rag/cache`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **TLD** | Top-Level Domain (e.g., `.home`, `.com`). |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for raphael-rag due to its async support and automatic docs. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **Embedding** | A fixed-size numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. 0 = identical direction; 1 = orthogonal. Used here to compare embeddings. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant. |
| **fastembed** | A Python library by Qdrant that simplifies downloading and running embedding models locally. |
| **SHA-256** | A cryptographic hash function. Used here (truncated to 16 hex chars) to detect file changes without re-indexing unchanged content. |
| **Sidecar** | A companion service deployed alongside another service on the same host, providing supplementary functionality (here,

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:44 PM EST.*
