# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following BGE best practices.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` checks whether it exists and creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts an `IndexReq` containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` and returns semantically matching documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the lab-runner and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | same extensions |
| OtterWiki | SSH to `wiki.home` | `*.md` files |

It skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which files have changed, so only new or modified documents are pushed. Deleted files are detected and removed from the Qdrant collection via `FilterSelector` conditions.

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

Qdrant is bound to localhost on the Orin host — it is not exposed to the network. Only raphael-rag's port 8002 is reachable externally.

### Deployment Playbooks

The Ansible playbook **`deploy-orin-rag.yml`** handles initial deployment of raphael-rag to the Orin host. It sets up the FastAPI application, configures the fastembed cache path, and ensures the Qdrant client connects to the correct port (parameterized as `{{ qdrant_port }}`).

The **`migrate-tier0-to-orin-nano.yml`** playbook contains a template for the raphael-rag server code, used during tier migrations. It mirrors the same structure — `ensure_collection()`, `DocItem`/`IndexReq` models, and the `QdrantClient` connection — but uses templated variables for the Qdrant port and RAG root path.

### Sync Execution

The `sync_rag.py` tool is invoked from the lab-runner's tool framework. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`. The `run()` function accepts a `reset` boolean: when true, it forces a full re-index (wiping the collection first); when false, it performs an incremental update based on hash comparison.

The sync flow is:

1. Collect documents from homelab-iac, lab-runner, and OtterWiki
2. Compute SHA-256 hashes and compare against the cache
3. POST changed/new documents to `{RAG_URL}/index`
4. POST deletions for stale entries
5. Update the hash cache file

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search. |
| **Qdrant** | The specific vector database used here; an open-source vector similarity search engine. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning; similar texts produce similar vectors. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin). |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. |
| **SHA-256** | A cryptographic hash function; here used to detect file changes by comparing content digests. |
| **Fastembed** | A lightweight Python library for generating text embeddings without heavy dependencies. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative configuration files (YAML, etc.). |
| **OtterWiki** | A lightweight wiki engine used in the homelab for documentation. |
| **Playbook** | An Ansible automation script defining tasks to deploy or configure services. |
| **FilterSelector

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:19 PM EST.*
