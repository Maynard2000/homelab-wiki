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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval accuracy.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

The `ensure_collection()` function runs at app startup and creates the collection only if it does not already exist.

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync script runs on the lab-runner and collects documents from three sources:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | same extensions |
| OtterWiki | SSH to `WIKI_HOST` | `*.md` files |

It skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. It also excludes `inventory.json` and `static/sw.js` by name. All document text is passed through `redact_text()` before indexing to strip secrets.

Incremental sync works via SHA-256 hashing. A cache file at `~/.cache/raphael_rag_hashes.json` stores the previous digest for each document (keyed by source + path). Only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the old hash cache but missing from the current scan) are also tracked and removed from the collection.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `SSH_USER` | `$USER` or `ubuntu` | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | network |

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The migration playbook `migrate-tier0-to-orin-nano.yml` also contains the raphael-rag server template, reflecting a historical migration of workloads between Orin nodes.

### Dependencies

The raphael-rag server requires:

- **FastAPI** — web framework
- **fastembed** — embedding model runtime (downloads BAAI/bge-small-en-v1.5 on first use)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response models

### Operational Flow

1. Qdrant starts as a service on Orin, listening on port 6333.
2. raphael-rag starts, connects to Qdrant, and ensures the `homelab_knowledge` collection exists.
3. The lab-runner periodically executes `sync_rag.py`, which scans repos and the wiki, diffs against the hash cache, and POSTs changed documents to `http://agx-orin.home:8002/index`.
4. Raphael queries the `/search` endpoint during conversations to retrieve relevant context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving factual accuracy. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling similarity search rather than exact-match queries. |
| **Qdrant** | The specific vector database used here — an open-source vector similarity search engine. |
| **Embedding** | A numerical representation (vector) of text that captures semantic meaning; similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve the RAG endpoints. |
| **fastembed** | A lightweight Python library for generating text embeddings using ONNX-optimized models. |
| **BAAI/bge-small-en-v1.5** | A compact English embedding model (384 dimensions) from the Beijing Academy of AI, optimized for retrieval tasks. |
| **SHA-256** | A cryptographic hash function used here to detect file changes by comparing content digests. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality. |
| **SSH** | Secure Shell — a protocol for remote command execution, used here to fetch wiki documents. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (YAML,

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:14 PM EST.*
