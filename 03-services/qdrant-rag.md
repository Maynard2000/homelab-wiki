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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic similarity queries against the indexed documents.

### Document Sources

The `sync_rag.py` script collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` (via SSH) |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

Each document is identified by a key derived from its source and path. A SHA-256 hash (truncated to 16 hex characters) is computed and stored in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are newly added — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current collection) are detected and removed from Qdrant. A `reset` flag forces a full re-index.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | 0.0.0.0 |

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles the initial deployment of raphael-rag on the Orin Nano (and later Orin). The `migrate-tier0-to-orin-nano.yml` playbook also contains raphael-rag setup tasks, templating the Qdrant port and RAG root path via Ansible variables (`{{ qdrant_port }}`, `{{ rag_root }}`).

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://192.168.1.128:8002`, pointing to the Orin host. The `WIKI_HOST` variable (used by `sync_rag.py` to SSH and collect OtterWiki markdown files) defaults to the Orin Nano host (`192.168.1.116`). Both are overridable via `.env` or environment variables.

### Sync Invocation

`sync_rag.py` is invoked as a tool from the lab-runner assistant. The `run()` function accepts a `reset` boolean. It collects all documents, diffs against the hash cache, and POSTs the changed set to `{RAG_URL}/index`. The `_rag_node_label()` helper resolves the RAG URL hostname to a friendly `hostname (IP)` label using `inventory.json` for display purposes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and allows fast nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is a compact English model producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings, used here to run the BGE model locally. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values closer to 0 mean more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding and search for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function. Used here to fingerprint document content so only changed files are re-indexed. |
| **Orin** | The Jetson Orin host (`192.168.1.128`) running Qdrant and raphael-rag. |
| **lab-runner** | The node that executes the sync pipeline and hosts the Raphael assistant tooling. |
| **OtterWiki** | A lightweight wiki application. Its markdown pages are one of the three document sources indexed by raphael-rag. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:33 AM EST.*
