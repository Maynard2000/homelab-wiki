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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

A single collection named `homelab_knowledge` is created on first startup. Its vector configuration uses:

| Setting | Value |
|---|---|
| Dimension | 384 |
| Distance metric | Cosine |

The collection is auto-created by the `ensure_collection()` function at app startup if it does not already exist.

### API Endpoints & Data Models

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`POST /search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` | Local repo scan (`~/homelab-iac`) |
| `lab-runner` | Local repo scan (`~/lab-runner`) |
| `otterwiki` | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted via `redact_text()` before indexing.

Incremental sync is achieved by hashing each document's text with SHA-256 (first 16 hex chars) and comparing against a local cache at `~/.cache/raphael_rag_hashes.json`. Only new or changed documents are sent to the `/index` endpoint. Deleted files (present in the previous hash cache but absent from the current scan) are also tracked for removal. A full reset is available via the `reset` parameter.

## Deployment & Wiring

### Ports & Network

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

raphael-rag is configured in `config.py` as:

```python
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

where `ORIN_HOST` defaults to `agx-orin.home`. The Qdrant client inside `server.py` connects to `http://localhost:6333`, meaning both services co-reside on the Orin machine.

### Ansible Playbooks

Deployment is managed through the `deploy-orin-rag.yml` playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. A separate migration playbook (`migrate-tier0-to-orin-nano.yml`) contains the same server template, indicating the RAG stack was migrated to the Orin Nano at some point in the homelab's evolution.

### Dependencies

The raphael-rag server requires:

- **FastAPI** — ASGI web framework
- **fastembed** — lightweight embedding library (wraps ONNX models)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — request/response schema validation

The sync tool on lab-runner depends on the lab-runner's `config.py` for `RAG_URL` and `WIKI_HOST`, and uses `run_ssh` for remote wiki document collection.

### Operational Notes

- The `RAG_INDEX_URL` is constructed as `{RAG_URL}/index` in the sync tool.
- The hash cache file (`~/.cache/raphael_rag_hashes.json`) should be preserved between sync runs to enable incremental updates.
- The `inventory.json` file is explicitly excluded from indexing to prevent leaking node topology into the vector store.
- Wiki documents are fetched via SSH with a 12-second timeout and 4-second connect timeout, tagged as `rag_wiki`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web servers, used by FastAPI. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of Artificial Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. Used here to compare document embeddings. |
| **Embedding** | A fixed-length numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **FastAPI** | A modern Python web framework for building APIs, chosen for its async support and automatic schema validation. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models; fastembed uses ONNX runtime for efficient inference. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest; used here to detect file changes between sync runs. |
| **Sidecar** | A companion service deployed alongside a primary application to extend

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:11 PM EST.*
