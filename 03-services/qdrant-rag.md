# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** together form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is a vector similarity search engine that stores document embeddings. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

Both services run on the **Orin** host (`orin` / `192.168.1.128`). raphael-rag connects to Qdrant over localhost (`http://localhost:6333`), avoiding network hops for the embedding-heavy workload and keeping the attack surface minimal. The raphael-rag API is exposed on port **8002**, reachable at `http://192.168.1.128:8002` as configured by the `RAG_URL` environment variable in `config.py`.

```
┌─────────────────────────────────────────────┐
│  Orin (192.168.1.128)                       │
│                                             │
│  ┌───────────────┐     ┌────────────────┐   │
│  │  raphael-rag   │────▶│  Qdrant DB    │   │
│  │  :8002         │     │  :6333        │   │
│  └───────┬───────┘     └────────────────┘   │
│          │                                   │
└──────────┼───────────────────────────────────┘
           │  HTTP (index / search)
           ▼
   sync_rag.py (lab-runner)
```

The sync pipeline (`sync_rag.py`) runs on the **lab-runner** node. It collects documents from three sources, hashes them, and pushes only changed or new content to the `/index` endpoint on raphael-rag.

## Configuration & Components

### Embedding Model

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors with **cosine distance** as the similarity metric. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. On first startup, `ensure_collection()` checks whether it exists and creates it with `VectorParams(size=384, distance=Distance.COSINE)` if missing. All documents from every source land in this one collection.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents (with optional `reset`) |
| `/search` | POST | Semantic similarity search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag that wipes and rebuilds the collection.

### Document Sources & Filtering

`sync_rag.py` collects from three origins:

| Source | Location | Filter |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | same extensions |
| OtterWiki | SSH to wiki host, `/opt/otterwiki/app-data/repository` | `.md` only |

Skipped directories include `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. The files `inventory.json` and `static/sw.js` are explicitly excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Deletion Detection

Each document is keyed by `source + path`. A SHA-256 digest (first 16 hex chars) is computed and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose digest changed (or that are new) are sent to `/index`. Stale entries — keys present in the previous hash cache but absent from the current scan — are detected and deleted from Qdrant via a `FilterSelector` with a `FieldCondition` matching on the document path.

## Deployment & Wiring

### Ports

| Service | Port | Bind |
|---|---|---|
| Qdrant | 6333 | localhost only |
| raphael-rag | 8002 | network-facing |

### Ansible Playbooks

Two playbooks manage deployment on Orin:

- **`deploy-orin-rag.yml`** — the primary playbook that installs and configures raphael-rag on the Orin Nano (and by extension Orin). It templates the server script, sets up the cache directory, and ensures the FastAPI app starts.
- **`migrate-tier0-to-orin-nano.yml`** — a migration playbook that also provisions the RAG sidecar as part of moving tier-0 services to the Orin Nano. It uses the same `server.py` template with a templated `qdrant_port` variable.

### Environment Variables

The key variable in `config.py` is:

```
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")
```

This defaults to `http://192.168.1.128:8002`. The `sync_rag.py` script derives the index endpoint as `{RAG_URL}/index`.

### Running sync_rag.py

The sync tool is invoked from the lab-runner with optional flags:

- **`reset=True`** — forces a full re-index, clearing the hash cache and sending all documents regardless of prior state.
- **Default (incremental)** — only changed or new documents are pushed; deletions are detected and removed.

The tool resolves the RAG node label by parsing `inventory.json` on the lab-runner, matching the IP or hostname from `RAG_URL` to a known node entry.

### Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Qdrant**: must be running and accessible on `localhost:6333`
- **SSH access**: lab-runner needs SSH connectivity to the wiki host for OtterWiki document collection

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching relevant documents from a knowledge base before generating an answer. |
| **FastAPI** | A modern Python web framework for building APIs, used here to expose the `/index` and `/search` endpoints. |
| **BGE** | BAAI General Embeddings — a family of embedding models from the Beijing Academy of Artificial Intelligence. `bge-small-en-v1.5` is the small English variant. |
| **Embedding** | A fixed-length numerical vector (here, 384 floats) that represents the semantic meaning of a text chunk. Similar texts produce similar vectors. |
| **Cosine Distance** | A similarity metric measuring the angle between two vectors. Lower cosine distance means more similar content. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vectors — the core operation being "find the nearest vectors to this query vector." |
| **Sidecar** | A companion service running alongside another service (here, alongside the LLM inference server on Orin) to provide supplementary functionality. |
| **SHA-256** | A cryptographic hash function producing a 256-bit digest. Used here (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:56 PM EST.*
