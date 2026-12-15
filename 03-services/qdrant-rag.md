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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality, following the BGE model's recommended usage.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Client URL | `http://localhost:6333` |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`/index`** — accepts a JSON body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body and returns semantically matching documents from the collection.

### Document Sources & Sync Pipeline

`sync_rag.py` collects documents from three origins:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki (`wiki.home`) | SSH into wiki host, read `/opt/otterwiki/app-data/repository` |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. The file `inventory.json` and `static/sw.js` are explicitly excluded.

Each document's text is passed through `redact_text()` before indexing, ensuring secrets are stripped. A SHA-256 hash (truncated to 16 characters) is computed per document and cached in `~/.cache/raphael_rag_hashes.json`. On subsequent runs, only documents whose hash has changed — or that are new — are sent to the `/index` endpoint. Deleted documents (present in the previous hash cache but absent from the current scan) are also tracked and removed from the collection.

A `reset` flag forces a full re-index, clearing the collection and re-uploading everything.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only, so it is not reachable from other hosts. Only raphael-rag's port 8002 is exposed on the network.

### Ansible Playbooks

Two playbooks handle deployment to the Orin Nano / Orin hosts:

- **`deploy-orin-rag.yml`** — deploys the raphael-rag FastAPI application to the Orin host. It templates the server code with the correct Qdrant port and RAG root path.
- **`migrate-tier0-to-orin-nano.yml`** — handles migration of tier-0 services (including RAG) to the Orin Nano. It templates the same `server.py` structure with parameterized paths (`{{ rag_root }}/cache`, `{{ qdrant_port }}`).

### Sync Execution

The `sync_rag.py` script is invoked from the lab-runner toolchain. It resolves the RAG node label by cross-referencing `RAG_URL` against `~/lab-runner/inventory.json` for human-readable logging. The sync function:

1. Collects documents from all three sources.
2. Compares SHA-256 hashes against the local cache.
3. Sends changed/new documents to `{RAG_URL}/index`.
4. Removes stale entries from the Qdrant collection.
5. Updates the hash cache file.

The wiki document collection uses `run_ssh()` to execute a Python one-liner on the wiki host that walks the repository directory, reads all `.md` files, and returns them as JSON. This avoids needing a direct filesystem mount.

### Data Flow Summary

```
lab-runner                          Orin
┌──────────────┐    POST /index    ┌──────────────┐    gRPC/HTTP    ┌─────────┐
│ sync_rag.py  │──────────────────▶│ raphael-rag  │────────────────▶│ Qdrant  │
│ (hash diff)  │                   │ (embed docs) │                 │ :6333   │
└──────────────┘                   └──────────────┘                 └─────────┘
```

Documents flow from the lab-runner through HTTP to raphael-rag, which generates embeddings using `fastembed` and upserts them into Qdrant. Search queries follow the reverse path: a query hits raphael-rag's `/search` endpoint, which embeds the query (with the BGE prefix), queries Qdrant for the nearest vectors, and returns matching documents.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and reducing hallucination. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings as

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:25 PM EST.*
