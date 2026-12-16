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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to align with the BGE model's asymmetric retrieval design.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest or reset documents |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the entire collection is cleared before re-indexing.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` (SSH) | `.md` |

The sync process works as follows:

1. **Collect** — Walks each repo, skipping `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories. Also skips `inventory.json` and `static/sw.js`.
2. **Redact** — All text passes through `redact_text()` to strip secrets before indexing.
3. **Hash** — Each document is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`.
4. **Diff** — Only documents with changed hashes (or all documents on `--reset`) are sent to the `/index` endpoint.
5. **Delete stale** — Documents whose keys no longer exist in the current scan are removed from the index.

Wiki documents are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

### Key Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API base |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki SSH target |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the lab network at port 8002.

### Ansible Playbooks

Deployment is handled by the `deploy-orin-rag.yml` playbook, which templates the `server.py` file onto the Orin node. The playbook parameterizes the Qdrant port via `{{ qdrant_port }}` and the RAG root directory via `{{ rag_root }}`. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server definition for tier migration scenarios.

### Running a Sync

To trigger a full re-index from the lab-runner:

```bash
python -m tools.sync_rag --reset
```

For incremental updates (only changed files):

```bash
python -m tools.sync_rag
```

The sync tool resolves the RAG node label from `inventory.json` for logging purposes, mapping the IP in `RAG_URL` back to a hostname.

### Dependencies

raphael-rag requires:

- **FastAPI** — ASGI web framework
- **fastembed** — Lightweight embedding library (ONNX-based)
- **qdrant-client** — Python client for Qdrant
- **pydantic** — Request/response models

The BGE model weights are downloaded on first run and cached at `/opt/raphael-rag/cache`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like RAG or API. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate. |
| **ASGI** | Asynchronous Server Gateway Interface — the Python standard for async web frameworks (FastAPI uses this). |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction. |
| **Embedding** | A fixed-length numerical vector representing the semantic meaning of text. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. |
| **ONNX** | Open Neural Network Exchange — an open format for ML models enabling fast inference without heavy frameworks. |
| **Sidecar** | A companion service running alongside a main application, providing supplementary functionality (here, RAG for the assistant). |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:58 AM EST.*
