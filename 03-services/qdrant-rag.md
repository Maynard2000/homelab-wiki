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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using **cosine distance** for similarity scoring. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first boot. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at startup and creates the collection only if it doesn't already exist, making the service idempotent.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts a JSON body containing a list of `DocItem` objects, each with `source`, `path`, and `text` fields. A `reset` flag allows a full re-index.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only new or changed files are sent to `/index`.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. Specific files like `inventory.json` and `static/sw.js` are also skipped.
- **Wiki collection**: OtterWiki documents are fetched via SSH from `wiki.home` (resolved from `WIKI_HOST`, defaulting to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.
- **Stale deletion**: Files that previously existed but are now gone are tracked and removed from the Qdrant index.
- **Reset mode**: Passing `reset=True` forces a full re-index of all documents.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin host for RAG |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP (FastAPI) |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the Orin's network interface at port 8002.

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` from Ansible inventory. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server template, indicating the service was migrated to the Orin Nano at some point in the lab's evolution.

### Data Flow

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from all three sources.
2. Changed documents are POSTed as JSON to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `fastembed` (BAAI/bge-small-en-v1.5) and upserts the vectors into Qdrant's `homelab_knowledge` collection.
4. When Raphael needs context, it queries `/search` on raphael-rag, which performs a cosine similarity search against Qdrant and returns the most relevant document chunks.

### File Layout on Orin

| Path | Purpose |
|---|---|
| `/opt/raphael-rag/` | App root directory |
| `/opt/raphael-rag/cache/` | fastembed model cache |
| Qdrant storage | Managed by Qdrant on port 6333 |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes by comparing content fingerprints. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution, used to fetch wiki documents. |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data exchange. |
| **BGE**

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:18 AM EST.*
