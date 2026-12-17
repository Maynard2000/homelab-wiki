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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `*.md` in `/opt/otterwiki/app-data/repository` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files such as `inventory.json` and `static/sw.js` are excluded. All collected text passes through `redact_text()` before indexing.

Incremental sync is achieved via SHA-256 hashing. A hash cache is persisted at `~/.cache/raphael_rag_hashes.json`. On each run, only documents whose digest has changed (or new documents) are sent to the `/index` endpoint. Deleted documents are detected by comparing previous hashes against the current file set and removed from the collection.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

Qdrant is bound to localhost only — raphael-rag connects via `http://localhost:6333`. The raphael-rag API is reachable on port 8002 from the lab network.

### Environment Variables

From `config.py`:

- **`ORIN_HOST`** — defaults to `agx-orin.home`
- **`RAG_URL`** — defaults to `http://{ORIN_HOST}:8002`
- **`WIKI_HOST`** — defaults to `ORIN_NANO_HOST` (used by `sync_rag.py` to SSH into OtterWiki)

### Ansible Playbooks

Deployment is managed through Ansible playbooks in the `homelab-iac` repository:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG components) to the Orin Nano. This playbook templates the raphael-rag server code, substituting `{{ rag_root }}` for the cache path and `{{ qdrant_port }}` for the Qdrant connection port.

### Running a Sync

To trigger a full or incremental index rebuild, invoke the `sync_rag` tool from lab-runner. Pass `reset=True` for a full rebuild (clears the collection first). The tool resolves the RAG node label from `inventory.json` for logging, then POSTs the batch of changed documents to `{RAG_URL}/index`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more semantically similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag REST API. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without requiring a GPU or heavy dependencies. |
| **BGE** | "BAAI General Embedding" — a family of open-source embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **Sidecar** | A companion service deployed alongside a primary application (here, alongside the LLM inference server on Orin) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes by comparing short digests of document text. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (YAML, Python) rather than manual setup. |
| **OtterWiki** | A lightweight, Markdown-based wiki engine used as the homelab's documentation store. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:13 AM EST.*
