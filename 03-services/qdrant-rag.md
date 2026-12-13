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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app (titled *"Raphael RAG Sidecar (Orin Nano)"*) exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically similar documents from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH into wiki host, collect `.md` files |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current scan) are also tracked for deletion.

The `run()` function accepts a `reset` parameter: when true, all documents are re-indexed and the hash cache is rebuilt from scratch.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API base URL |
| `WIKI_HOST` | `192.168.1.116` (Orin Nano) | OtterWiki host for doc collection |
| `SSH_USER` | current user | SSH user for wiki doc retrieval |

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `orin` (`192.168.1.128`) |
| raphael-rag | 8002 | `orin` (`192.168.1.128`) |

Qdrant is bound to localhost only — raphael-rag connects via `http://localhost:6333`. The raphael-rag API is reachable on the network at port 8002.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct `qdrant_port` and `rag_root` variables.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services to the Orin Nano. It includes the raphael-rag server code as a template, parameterizing the Qdrant connection URL via `{{ qdrant_port }}`.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`, providing human-readable node identification in logs. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Data Flow Summary

1. `sync_rag.py` scans local repos and SSH-collects wiki markdown.
2. Documents are redacted, hashed, and diffed against the local hash cache.
3. Changed/new documents are POSTed to `http://192.168.1.128:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends search requests to raphael-rag, which embeds the query (with the BGE prefix), searches Qdrant, and returns relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on its training data. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search. |
| **Qdrant** | The specific open-source vector database used here, running on port 6333.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:11 AM EST.*
