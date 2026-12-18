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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the `homelab_knowledge` collection if it doesn't already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — Accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the existing collection is wiped before re-indexing.
- **`POST /search`** — Accepts a search query, embeds it with the BGE query prefix, and returns semantically similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

It only processes files with extensions `.md`, `.yaml`, `.yml`, and `.py`, skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document's text is redacted (via `redact_text`) before indexing to strip secrets.

Incremental sync is achieved by maintaining a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and issuing filter-based deletions to Qdrant. A `reset` flag forces a full re-index.

## Deployment & Wiring

### Ports & URLs

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The Qdrant client inside raphael-rag connects to `http://localhost:6333`, so port 6333 does not need to be exposed externally.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook:

1. Installs the raphael-rag application to the Orin host.
2. Templates the `server.py` file with the correct `qdrant_port` variable.
3. Sets up the FastEmbed cache directory at the configured `rag_root`.
4. Ensures the Qdrant service is running and accessible on the expected port.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag configuration, reflecting a migration path where RAG services were evaluated for placement on the Orin Nano. The current canonical deployment targets the **Orin** (`agx-orin.home`).

### Running the Sync

The sync pipeline is invoked as a tool within the lab-runner framework:

```
sync_rag(reset=False)   # incremental update
sync_rag(reset=True)    # full rebuild
```

It reads `RAG_URL` and `WIKI_HOST` from `config.py` (which loads from `.env`), collects documents, computes hashes, and POSTs the delta to the `/index` endpoint. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Key Dependencies

- **Python**: `fastapi`, `qdrant-client`, `fastembed`, `pydantic`
- **External**: Qdrant vector database (running on Orin)
- **SSH access**: lab-runner needs SSH access to `wiki.home` (Orin Nano) to pull OtterWiki markdown files

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate with each other over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes by comparing content fingerprints. |
| **SSH** | Secure Shell — a protocol for securely accessing remote machines; used to pull wiki documents from Orin Nano. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web, used for all API calls here. |
| **JSON** | JavaScript Object Notation — a lightweight data format used for request/response bodies between sync_rag and raphael-rag. |
| **FastAPI** | A modern Python web framework for building APIs, used to serve the raphael-rag endpoints. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; values closer to 0 mean more similar. Used by Qdrant for semantic matching. |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:52 AM EST.*
