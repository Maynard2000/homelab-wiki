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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following BGE best practices.

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()` which creates the **`homelab_knowledge`** collection if it does not already exist. The collection is configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. Documents are embedded and upserted into Qdrant.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is **redacted** (via `redact_text`) before indexing, ensuring secrets never enter the vector store. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current set and removed from Qdrant accordingly.

The `reset` flag forces a full re-index, clearing the collection first.

### Key Configuration Variables

From `config.py`:

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://{ORIN_HOST}:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Hostname of the Orin node |
| `WIKI_HOST` | `{ORIN_NANO_HOST}` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed to the network. raphael-rag is reachable on port 8002 from other lab nodes.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook ensures the FastAPI app, its cache directory, and the Qdrant connection are properly configured.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, reflecting a migration path for the RAG workload.

### Running the Sync

The sync is invoked as a tool call from the Raphael assistant or manually from lab-runner. It can be run with or without the `reset` flag:

```bash
# Incremental sync (only changed docs)
python -m tools.sync_rag

# Full re-index
python -m tools.sync_rag --reset
```

The tool resolves the RAG node label by looking up the `RAG_URL` hostname against `inventory.json` on lab-runner, providing human-readable output about which node is being targeted.

### Data Flow Summary

1. **sync_rag.py** collects `.md`, `.yaml`, `.yml`, `.py` files from homelab-iac, lab-runner, and OtterWiki.
2. Files are redacted, hashed, and diffed against the local hash cache.
3. Changed/new documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
5. At query time, the Raphael assistant sends a search request to `/search`, receives relevant chunks, and injects them into the LLM prompt context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge base and injected into an LLM prompt to improve answer accuracy. |
| **Vector DB** | A database optimized for storing and searching high-dimensional vector embeddings, enabling semantic similarity search rather than keyword matching. |
| **Embedding** | A numerical representation (array of floats) of text that captures its semantic meaning. Similar texts produce similar vectors. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors. A smaller cosine distance means more similar content. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:07 PM EST.*
