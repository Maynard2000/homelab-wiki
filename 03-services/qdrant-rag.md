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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` checks whether the collection exists and creates it with:

- **Vector size:** 384
- **Distance metric:** Cosine

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection. The `/search` endpoint accepts a `SearchReq` body for similarity queries.

### sync_rag.py — Document Sync Pipeline

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `*.md` files |

Key behaviors:

- **Incremental hashing:** Each document is SHA-256 hashed (first 16 hex chars). A cache at `~/.cache/raphael_rag_hashes.json` tracks previous hashes. Only new or changed documents are sent to `/index`.
- **Redaction:** All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules:** Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Deletion detection:** Documents present in the hash cache but absent from the current scan are identified as stale and removed from the Qdrant index.
- **Reset mode:** Passing `reset=True` clears the collection and re-indexes everything from scratch.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner over the local network.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables such as `{{ rag_root }}` for the application root and `{{ qdrant_port }}` for the Qdrant connection port. The playbook also handles the initial setup of the FastAPI application directory and its dependencies.

A separate migration playbook, **`migrate-tier0-to-orin-nano.yml`**, contains the same raphael-rag server template, indicating the service was migrated or is being standardized across nodes.

### Runtime Dependencies

- **Python packages:** `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Model files:** Downloaded automatically by `fastembed` on first run and cached at `/opt/raphael-rag/cache`
- **Qdrant:** Must be running and accessible at `http://localhost:6333` before raphael-rag starts

### Data Flow Summary

1. `sync_rag.py` on lab-runner collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using BAAI/bge-small-en-v1.5 and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, searches Qdrant, and returns matching passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **BGE** | BAAI General Embedding — a family of embedding models by the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings, wrapping ONNX-optimized models like BGE. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Range 0–2; lower means more similar. |
| **Sidecar** | A companion service running alongside a main application, providing supplementary functionality (here, RAG search for the Raphael assistant). |
|

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:34 AM EST.*
