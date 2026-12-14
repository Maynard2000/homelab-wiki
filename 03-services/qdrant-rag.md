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

The single collection is named `homelab_knowledge`. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes two primary Pydantic models:

- **`DocItem`** — a single document with fields `source`, `path`, and `text`.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag. When `reset` is `True`, the collection is wiped before re-indexing.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files only |

The sync process works as follows:

1. **Collect** — Walk each repository, skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Specific files like `inventory.json` and `static/sw.js` are also excluded.
2. **Redact** — Every document passes through `redact_text()` to strip secrets before indexing.
3. **Hash** — Each document is SHA-256 hashed (first 16 hex characters). Hashes are cached in `~/.cache/raphael_rag_hashes.json`.
4. **Diff** — Only documents whose hash has changed (or all documents on a `--reset` run) are sent to the `/index` endpoint.
5. **Stale removal** — Documents that existed in the previous hash cache but are no longer present in the source are identified and removed from the index.

Wiki documents are fetched over SSH from `wiki.home` (resolved via `WIKI_HOST`, which defaults to `ORIN_NANO_HOST`). The script runs a remote Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files and returns them as JSON.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner and other homelab nodes.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the homelab-iac repository. This playbook templates the `server.py` file onto the Orin node, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook also handles the initial collection creation and service startup.

A separate migration playbook, **`migrate-tier0-to-orin-nano.yml`**, contains the same raphael-rag server template, indicating the service was migrated or is being prepared for migration between Orin nodes.

### Server Startup

On startup, `server.py` calls `ensure_collection()` which checks whether the `homelab_knowledge` collection exists in Qdrant. If not, it creates it with the correct vector parameters. The `TextEmbedding` model is loaded once at module level and reused for all requests.

### Sync Invocation

The sync tool is invoked from the lab-runner via `sync_rag.run()`. It accepts a `reset` keyword argument for full re-indexing. The tool resolves the RAG node label from `inventory.json` for logging purposes, then POSTs the batch of changed documents to `{RAG_URL}/index`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving answer accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. It stores embeddings (numerical representations of text) and finds the most similar ones to a query vector. |
| **Embedding** | A fixed-length numerical vector (here, 384 numbers) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings locally, without needing a GPU or heavy frameworks. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:03 AM EST.*
