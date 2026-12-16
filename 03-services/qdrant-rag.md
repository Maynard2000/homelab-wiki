# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Client URL | `localhost:6333` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`/index`** — Accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. On reset, the collection is wiped before re-indexing.
- **`/search`** — Accepts a `SearchReq` payload and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or new documents — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current scan) are also tracked for deletion.

The `reset` flag forces a full re-index, ignoring the hash cache.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the Orin's LAN address at port 8002.

### Playbooks

The Ansible playbook `deploy-orin-rag.yml` handles initial deployment of raphael-rag on the Orin Nano (and later Orin). It templates the `server.py` file with the correct Qdrant port and RAG root path, ensuring the `FASTEMBED_CACHE_PATH` and `QdrantClient` URL are set correctly. The playbook `migrate-tier0-to-orin-nano.yml` also contains the raphael-rag server definition, reflecting a migration of services to the Orin Nano tier.

### Data Flow Summary

1. **sync_rag.py** (lab-runner) scans repos and fetches wiki pages via SSH.
2. Documents are hashed and diffed against the local cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query (with the BGE prefix), searches Qdrant, and returns matching passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **FastAPI** | A modern Python web framework used to build raphael-rag's HTTP API. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **fastembed** | A lightweight Python library for generating text embeddings, wrapping ONNX-based models. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance = more similar. |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference stack on Orin). |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes between sync runs. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **SSH** | Secure Shell — a protocol for remote command execution, used to fetch wiki documents. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (here, the `homel

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:31 PM EST.*
