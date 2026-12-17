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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For query-time embeddings, a prefix string is prepended:

> `Represent this sentence for searching relevant passages: `

This prefix improves retrieval quality by signalling to the model that the input is a search query rather than a document passage.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which checks whether the collection `homelab_knowledge` exists. If not, it creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns the top-matching chunks from Qdrant.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted (secrets stripped) before indexing.

Incremental updates are handled via a SHA-256 hash cache stored at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and issuing filter-based deletes against Qdrant.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` variable in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when pushing documents.

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}`. A separate migration playbook (`migrate-tier0-to-orin-nano.yml`) contains the same server template, indicating the RAG stack was migrated from an earlier host to the Orin Nano tier at some point.

### Data Flow Summary

1. **sync_rag.py** (lab-runner) collects and hashes documents from repos and OtterWiki.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. **raphael-rag** embeds each document chunk using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant on `localhost:6333`.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query and retrieves semantically similar chunks from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before answering, improving accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag HTTP API. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of Artificial Intelligence. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **SHA-256** | A cryptographic hash function producing a 256-bit fingerprint; used here to detect file changes. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **Upsert** | A database operation that inserts a record if it doesn't exist, or updates it if it does. |
| **Playbook** | An Ansible YAML file defining automated deployment or configuration tasks. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:51 PM EST.*
