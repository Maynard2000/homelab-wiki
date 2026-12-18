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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at import time and creates the collection only if it doesn't already exist, making the service idempotent on restart.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the existing collection is wiped before re-indexing.

### Document Sources & Sync Pipeline

`sync_rag.py` orchestrates incremental indexing from three sources:

| Source | Location | Method |
|---|---|---|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `/opt/otterwiki/app-data/repository` | SSH to wiki host |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are collected. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but absent from the current scan) are also tracked for removal.

The wiki source is fetched over SSH using `run_ssh`, which executes a Python one-liner on the wiki host to collect all `.md` files as JSON. This avoids needing a direct filesystem mount.

### Key Configuration Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the homelab network at port 8002.

### Ansible Playbooks

The **`deploy-orin-rag.yml`** playbook handles initial deployment of raphael-rag to the Orin host. It sets up the application directory, installs dependencies, and ensures the service is running. The **`migrate-tier0-to-orin-nano.yml`** playbook contains a template version of the server code that parameterizes the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}`, supporting migration scenarios between hosts.

### Running the Sync

The sync is invoked as a tool from the lab-runner context:

```bash
python -m tools.sync_rag          # incremental update
python -m tools.sync_rag --reset  # full rebuild
```

The `run()` function collects all documents, diffs against the hash cache, and POSTs the delta to `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG host's human-readable name from `inventory.json` for logging purposes.

### Data Flow Summary

1. **sync_rag.py** scans local repos and SSH-fetches wiki pages.
2. Documents are redacted, hashed, and diffed against the local cache.
3. Changed/new docs are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5`.
5. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
6. At query time, the search endpoint embeds the query (with BGE prefix) and performs a cosine similarity search against the collection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's prompt is enriched with relevant documents retrieved from a knowledge base, improving factual accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embedding vectors. |
| **BGE** | BAAI General Embedding — a family of embedding models by the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies like PyTorch. |
| **Cosine distance** | A similarity

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:06 AM EST.*
