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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors using cosine distance. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` creates it with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag to wipe and rebuild the collection. The `/search` endpoint accepts a `SearchReq` body for semantic queries.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` files |

The sync tool skips directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. It also excludes `inventory.json` and `static/sw.js` for security. All document text is passed through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks document digests. On each run, `sync_rag.py` compares current hashes against the cache and only sends changed or new documents to the `/index` endpoint. Deleted files are detected by comparing old keys against new keys, and stale vectors are removed from Qdrant. A `reset=True` flag forces a full rebuild.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|---|---|---|
| Qdrant | 6333 | `agx-orin.home` |
| raphael-rag | 8002 | `agx-orin.home` |

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://agx-orin.home:8002`. The `WIKI_HOST` for OtterWiki document collection defaults to `orin-nano.home`.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook, which templates the `server.py` file onto the Orin host. The playbook parameterizes the Qdrant port via `{{ qdrant_port }}` and the RAG root directory via `{{ rag_root }}`. A separate **`migrate-tier0-to-orin-nano.yml`** playbook exists for migrating services to the Orin Nano tier, also templating the raphael-rag server code.

### Sync Execution

`sync_rag.py` is invoked as a tool from the lab-runner. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json`. The tool description reads: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

Wiki documents are fetched via SSH (`run_ssh`) to the `WIKI_HOST`, reading from `/opt/otterwiki/app-data/repository` with a 12-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as high-dimensional vectors and supports fast approximate nearest-neighbor queries. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the lightweight English variant producing 384-dim vectors. |
| **fastembed** | A Python library for running embedding models locally with minimal dependencies, used here to generate vectors without a GPU server. |
| **Cosine distance** | A similarity metric measuring the cosine of the angle between two vectors. Values range from −1 to 1; higher means more similar. Preferred for normalized text embeddings. |
| **Sidecar** | A lightweight companion service running alongside another service on the same host, handling a specific concern (here, embedding and search) without bloating the main application. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here (truncated to 16 hex chars) to detect file changes between sync runs. |
| **Hash cache** | A local JSON file storing per-document digests so the sync tool can skip unchanged files and only push deltas. |
| **`redact_text()`** | A utility that strips secrets, tokens, and credentials from document text before indexing, preventing sensitive data from entering the vector store. |
| **Orin** | NVIDIA Jetson AGX Orin — the homelab's primary GPU-equipped edge server hosting LLM inference, Qdrant, and raphael-rag. |
| **OtterWiki** | A lightweight Markdown-based wiki running on the homelab, whose pages are indexed into the RAG knowledge base for semantic search. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:04 AM EST.*
