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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` boolean. When `reset` is true, the entire collection is cleared before re-indexing.
- **`POST /search`** — accepts a search request, embeds the query text, and returns the most similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python |

It filters to allowed extensions (`.md`, `.yaml`, `.yml`, `.py`), skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document's text is **redacted** (via `redact_text`) before indexing to strip secrets. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which documents have changed since the last sync, so only new or modified files are pushed. Deleted files are detected and removed from the index as well.

Wiki documents are collected by SSHing into the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) and running a Python one-liner that reads all `.md` files from `/opt/otterwiki/app-data/repository`.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |
| `ORIN_HOST` | `agx-orin.home` | Orin host running Qdrant + RAG |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the lab network at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag FastAPI application on the Orin host. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition, templating the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`, indicating the service was migrated or is designed to be portable across nodes.

### Data Flow Summary

1. **Sync trigger**: `sync_rag.py` is invoked on lab-runner (manually or via the Raphael tool system).
2. **Collection**: Documents are gathered from `homelab-iac`, `lab-runner`, and OtterWiki.
3. **Diff**: SHA-256 hashes are compared against the local cache; only changed/new docs are queued.
4. **Push**: The changed documents are POSTed to `http://{ORIN_HOST}:8002/index`.
5. **Embed & store**: raphael-rag embeds each document using `bge-small-en-v1.5` and upserts the vectors into Qdrant's `homelab_knowledge` collection.
6. **Query**: At inference time, the Raphael assistant sends search queries to the `/search` endpoint, which returns semantically relevant chunks for prompt augmentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before answering, improving accuracy and grounding. |
| **Vector DB** | Vector Database — a database optimized for storing and searching high-dimensional numerical vectors (embeddings) by similarity. |
| **Qdrant** | The open-source vector database used here to store and query document embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **Embedding** | A numerical representation (vector) of text that captures its semantic meaning, enabling similarity search. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; smaller values mean more similar content. |
| **BGE** | BAAI General Embeddings — a family of embedding models by the Beijing Academy of Artificial Intelligence. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **SHA-256** | A cryptographic hash function used here to detect file changes between sync runs. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference stack) to provide supplementary

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:05 PM EST.*
