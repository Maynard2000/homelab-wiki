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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). For search queries, a prefix is prepended: `"Represent this sentence for searching relevant passages: "` — this is the standard BGE query-side instruction that improves retrieval quality.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at startup and creates the collection only if it doesn't already exist.

### API Models (Pydantic)

The FastAPI app defines these request/response schemas:

- **`DocItem`** — `source` (str), `path` (str), `text` (str)
- **`IndexReq`** — `docs: List[DocItem]`, `reset: bool = False`
- **`SearchReq`** — query text and result count

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

The sync process works as follows:

1. **Collect** — Walks each repo with `rglob("*")`, skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`.
2. **Redact** — Every document passes through `redact_text()` to strip secrets before indexing.
3. **Hash** — Each document's text is SHA-256 hashed (first 16 hex chars). Hashes are cached in `~/.cache/raphael_rag_hashes.json`.
4. **Diff** — Only documents with changed hashes (or all docs on `--reset`) are sent to the `/index` endpoint. Deleted files are detected by comparing old vs. new hash keys and sent as `deleted_items`.
5. **Push** — The payload is POSTed to `RAG_URL/index`.

Wiki documents are fetched via SSH from `WIKI_HOST` (defaults to `orin-nano.home`), reading from `/opt/otterwiki/app-data/repository`.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost |
| raphael-rag | 8002 | Orin |

### Environment Variables

Key variables from `config.py`:

- **`RAG_URL`** — defaults to `http://agx-orin.home:8002`
- **`ORIN_HOST`** — defaults to `agx-orin.home`
- **`WIKI_HOST`** — defaults to `orin-nano.home` (used by sync for wiki fetching)

### Playbooks

Two Ansible playbooks handle deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI sidecar to the Orin host.
- **`migrate-tier0-to-orin-nano.yml`** — Contains the raphael-rag server definition as a template, parameterizing the Qdrant port via `{{ qdrant_port }}` and the cache path via `{{ rag_root }}/cache`. This playbook was used during the migration of tier-0 services to the Orin Nano.

### Key Dependencies

- `fastapi` — API framework
- `fastembed` — Embedding model runtime (BAAI/bge-small-en-v1.5)
- `qdrant-client` — Python client for Qdrant
- `pydantic` — Request/response validation

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores high-dimensional vectors (embeddings) and supports fast approximate nearest-neighbor queries. |
| **FastAPI** | A modern Python web framework for building APIs, used here as the HTTP layer for raphael-rag. |
| **BGE** | "BAAI General Embedding" — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is the small English variant producing 384-dim vectors. |
| **fastembed** | A lightweight Python library for running embedding models locally without heavy dependencies. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from -1 to 1; higher means more similar. |
| **Sidecar** | A companion service running alongside another service on the same host, providing supplementary functionality (here, embedding + search for the Raphael assistant). |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here to detect document changes between sync runs. |
| **Pydantic** | A Python data validation library using type hints, used to define and validate API request/response models. |
| **OtterWiki** | A lightweight wiki engine used in the homelab (`wiki.home`) as a knowledge source for RAG indexing. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:05 PM EST.*
