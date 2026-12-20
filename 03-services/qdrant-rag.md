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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

On startup, `ensure_collection()` checks whether the `homelab_knowledge` collection exists. If not, it creates it with:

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
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash (truncated to 16 hex characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but missing from the current scan) are also removed from the index.

## Deployment & Wiring

### Ports

| Service | Host | Port |
|---|---|---|
| Qdrant | `agx-orin.home` | 6333 |
| raphael-rag | `agx-orin.home` | 8002 |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the single configuration point that `sync_rag.py` uses to reach the RAG sidecar.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook also handles the initial Qdrant collection setup.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook contains a similar templated version of the RAG server, reflecting a migration path where the RAG workload was considered for the Orin Nano tier.

### Running a Sync

To trigger a full re-index:

```bash
python -m tools.sync_rag --reset
```

For an incremental update (only changed/new files):

```bash
python -m tools.sync_rag
```

The `--reset` flag clears the hash cache and sends all collected documents with `reset: true` to the `/index` endpoint, causing Qdrant to drop and recreate the collection contents.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API endpoints. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the lightweight English variant used here. |
| **fastembed** | A Python library that provides easy-to-use embedding models (including BGE) without requiring heavy frameworks like PyTorch. |
| **Qdrant** | An open-source vector database optimized for similarity search. Stores embeddings and supports filtered nearest-neighbor queries. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. Values range from 0 (identical direction) to 1 (orthogonal). Lower = more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding + search for the main Raphael assistant). |
| **SHA-256** | A cryptographic hash function. Used here to detect file changes between sync runs without comparing full file contents. |
| **OtterWiki** | A lightweight, Markdown-based wiki engine running on the homelab. Its pages are one of the three document sources for the RAG index. |
| **Playbook** | An Ansible automation script (YAML) that defines steps to configure or deploy software on remote hosts. |
| **lab-runner** | The homelab node responsible for orchestration tasks, including running the `sync_rag.py` pipeline. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:07 PM EST.*
