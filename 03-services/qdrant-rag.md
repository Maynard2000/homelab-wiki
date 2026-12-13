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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). Queries are prefixed with `"Represent this sentence for searching relevant passages: "` before embedding — a requirement of the BGE model family for asymmetric retrieval.

### Qdrant Collection

A single collection named **`homelab_knowledge`** is created on first startup. Its vector configuration:

| Setting | Value |
|---|---|
| Dimensions | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

The `ensure_collection()` function runs at module load time and creates the collection only if it doesn't already exist.

### API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/index` | POST | Ingest documents |
| `/search` | POST | Semantic search |

The `/index` endpoint accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text` fields) and an optional `reset` boolean to wipe and rebuild the entire collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Location | File types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `/opt/otterwiki/app-data/repository` | `.md` only |

Key behaviors:

- **Incremental sync**: SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose content has changed are re-indexed.
- **Redaction**: All document text passes through `redact_text()` before indexing, stripping secrets.
- **Skip rules**: Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are excluded. The files `inventory.json` and `static/sw.js` are also skipped.
- **Deletion tracking**: Documents that exist in the previous hash cache but no longer appear in the collected set are flagged for removal from the Qdrant collection.
- **Wiki collection**: OtterWiki documents are fetched over SSH from `WIKI_HOST` (defaults to the Orin Nano at `192.168.1.116`), reading markdown files from the repository directory.

### Environment Variables

| Variable | Default | Role |
|---|---|---|
| `RAG_URL` | `http://192.168.1.128:8002` | raphael-rag API base |
| `WIKI_HOST` | Orin Nano (`192.168.1.116`) | OtterWiki SSH target |
| `SSH_USER` | Current user | SSH user for wiki fetch |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed on the network. raphael-rag is reachable on the LAN at port 8002.

### Ansible Playbooks

Two playbooks manage deployment:

- **`deploy-orin-rag.yml`** — Deploys the raphael-rag FastAPI application to the Orin host. This is the primary deployment playbook.
- **`migrate-tier0-to-orin-nano.yml`** — Contains a template version of the raphael-rag server code with parameterized paths (`{{ rag_root }}`, `{{ qdrant_port }}`), used during the migration of tier-0 services to the Orin Nano.

### Running the Sync

The sync tool is invoked as a Raphael tool named `sync_rag`. It accepts a `reset` flag to force a full rebuild. The tool description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

The pipeline flow:

1. Collect documents from all three sources (local repos + remote wiki via SSH).
2. Compute SHA-256 hashes and compare against the cached hash file.
3. Build a `to_index` list of new/changed documents and a `deleted_items` list of stale entries.
4. POST to `{RAG_URL}/index` with the document batch.
5. Update the hash cache file.

### Dependencies

- **Python packages**: `fastapi`, `pydantic`, `fastembed`, `qdrant-client`
- **Qdrant**: Must be running on localhost:6333 before raphael-rag starts
- **Model files**: Downloaded automatically by `fastembed` on first run and cached at `/opt/raphael-rag/cache`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **BGE** | BAAI General Embeddings

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:36 AM EST.*
