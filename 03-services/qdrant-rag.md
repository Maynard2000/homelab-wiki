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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which documents have changed since the last sync. Only new or modified documents are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hashes against the current set and removed from the collection.

The `RAG_URL` is resolved from `config.py`, defaulting to `http://agx-orin.home:8002`. The sync tool also resolves a human-readable node label from `inventory.json` for logging purposes.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

Qdrant is only accessed on localhost from raphael-rag. The raphael-rag API on port 8002 is the externally reachable endpoint, consumed by `sync_rag.py` on lab-runner and by the Raphael assistant for semantic search.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles deployment of raphael-rag to the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains raphael-rag setup logic, templating the Qdrant port and RAG root directory via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Environment Variables

The key variable is `RAG_URL` in `config.py`:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

This is consumed by `sync_rag.py` to build the index URL (`{RAG_URL}/index`). The `ORIN_HOST` variable defaults to `agx-orin.home`.

### Running a Sync

To trigger a full re-index (reset mode), call `sync_rag.run(reset=True)`. For incremental updates, call `sync_rag.run()` — it will compare hashes and only push changed documents. The tool is registered as a tool named `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search rather than exact-match lookups. |
| **Qdrant** | The open-source vector similarity search engine used here to store and query document embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API with automatic request validation and async support. |
| **Sidecar** | A companion service that runs alongside another service (here, alongside the LLM inference server) to provide supplementary functionality. |
| **Embedding** | A fixed-size numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the compact English variant used here. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors; lower values mean more similar. Preferred for normalized embeddings. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect file changes between sync runs. |
| **Fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies, used by raphael-rag. |
| **OtterWiki** | A lightweight wiki engine running on the homelab

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:04 AM EST.*
