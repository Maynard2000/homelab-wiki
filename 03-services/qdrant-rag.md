# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

[Qdrant](/glossary#qdrant) and **raphael-rag** form the retrieval-augmented generation ([RAG](/glossary#rag)) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side encoding convention.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Models (Pydantic)

The FastAPI app defines these request/response schemas:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — query text for semantic search.

### Document Sources

The `sync_rag.py` pipeline collects from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | Same extensions |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` files via SSH |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The files `inventory.json` and `static/sw.js` are explicitly excluded. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

A SHA-256 hash cache is stored at `~/.cache/raphael_rag_hashes.json`. On each run, `sync_rag.py` compares the current document digest against the cached value. Only documents that are new or changed are sent to the `/index` endpoint. Deleted documents (present in the old hash cache but missing from the current scan) are also tracked and removed from the index. A `reset=True` flag forces a full re-index.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | Orin host |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. The Qdrant client inside `server.py` connects to `http://localhost:6333` — a direct loopback connection with no external exposure.

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI sidecar to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services to the Orin Nano, including RAG-related configuration templating (e.g., `{{ rag_root }}`, `{{ qdrant_port }}`).

### Sync Invocation

The `sync_rag.py` tool is invoked from the lab-runner. It uses `run_ssh()` to pull OtterWiki markdown files from the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`), then POSTs the collected documents to `{RAG_URL}/index`. The tool is registered with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Node Label Resolution

The helper `_rag_node_label()` resolves the RAG host to a human-readable `hostname (IP)` label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs. Used here as the HTTP layer for raphael-rag. |
| **Sidecar** | A companion service that runs alongside a primary application, providing supporting functionality (here, embedding and search for the Raphael assistant). |
| **Embedding** | A fixed-length numerical vector representation of text, capturing semantic meaning. Similar texts produce similar vectors. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for generating text embeddings locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **SHA-256** | A cryptographic hash function. Used here to fingerprint document content so only changed files are re-indexed. |
| **OtterWiki** | A lightweight, Markdown-based wiki engine. The homelab's wiki content is one of the three document sources for the RAG index. |
| **Ansible playbook** | A YAML file defining automated deployment tasks. Used to deploy and configure raphael-rag across hosts. |
| **Loopback / localhost** | Network traffic that stays on the same machine (`

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:06 PM EST.*
