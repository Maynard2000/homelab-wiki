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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors with cosine distance as the similarity metric. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic models:

- **`DocItem`** — carries `source`, `path`, and `text` for each document chunk.
- **`IndexReq`** — wraps a list of `DocItem` objects with an optional `reset` flag (boolean, default `false`) that wipes and rebuilds the entire collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH to wiki host, collect `.md` files |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files (`inventory.json`, `static/sw.js`) are also excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

Incremental sync is achieved via a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hashes against the current file set and removed from the collection. A full reset (`reset=True`) bypasses the hash cache entirely.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `ORIN_NANO_HOST` (192.168.1.116) | OtterWiki SSH target |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache dir |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed on the network. raphael-rag is reachable on the LAN at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag FastAPI application on the Orin Nano (or Orin, depending on the tier migration). The playbook templates the server code inline, substituting Jinja2 variables such as `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

The **`migrate-tier0-to-orin-nano.yml`** playbook handles migration of the RAG stack to the Orin Nano node. It contains the same server code template with `QdrantClient(url="http://localhost:{{ qdrant_port }}")`, ensuring Qdrant remains a localhost dependency regardless of which physical node hosts the stack.

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It resolves the RAG node label by cross-referencing `RAG_URL` against `inventory.json` for human-readable display. The `run()` function accepts a `reset` keyword argument: when `True`, it forces a full re-index; when `False` (default), it performs an incremental update using the hash cache.

### Data Flow Summary

1. `sync_rag.py` collects and redacts documents from three sources.
2. Changed documents are POSTed to `http://192.168.1.128:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` via `fastembed`.
4. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the search endpoint embeds the query (with the BGE prefix) and performs a cosine similarity search against the collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence (BAAI). |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy frameworks. |
| **Qdrant** | An open-source vector similarity search engine that stores and queries high-dimensional vectors. |
| **Cosine distance**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:10 AM EST.*
