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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval quality (the BGE asymmetric retrieval pattern).

### Qdrant Collection

On startup, raphael-rag calls `ensure_collection()`, which creates the collection if it doesn't already exist:

| Setting | Value |
|---|---|
| Collection name | `homelab_knowledge` |
| Vector size | 384 |
| Distance metric | Cosine |

### API Endpoints

The FastAPI app exposes two primary routes:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. It embeds the text, upserts vectors into Qdrant, and handles stale-document deletion.
- **`POST /search`** — accepts a query string, embeds it with the BGE query prefix, and returns semantically similar chunks from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan (`~/homelab-iac`) |
| `lab-runner` repo | Local filesystem scan (`~/lab-runner`) |
| OtterWiki (`wiki.home`) | SSH into wiki host, read `/opt/otterwiki/app-data/repository` |

Key behaviors:

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`
- **Redaction:** All document text passes through `redact_text()` before indexing to strip secrets.
- **Incremental sync:** SHA-256 hashes (first 16 hex chars) are cached in `~/.cache/raphael_rag_hashes.json`. Only documents whose hash changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected and removed from the collection.
- **Reset mode:** Passing `reset=True` forces a full re-index of all documents.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `ORIN_HOST` | `agx-orin.home` | Host running Qdrant + RAG |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki host for doc collection |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag is reachable on the LAN at port 8002.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook:

1. Provisions the raphael-rag application directory on Orin.
2. Templates `server.py` with the correct `qdrant_port` variable.
3. Sets up the FastEmbed cache path under `{{ rag_root }}/cache`.
4. Ensures the Qdrant client connects to `http://localhost:{{ qdrant_port }}`.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag configuration, reflecting a migration path where the RAG sidecar was moved to or co-deployed alongside Orin Nano services.

### Running the Sync

The sync is invoked as a tool by the Raphael assistant or manually from lab-runner:

```bash
python -m tools.sync_rag          # incremental sync
python -m tools.sync_rag --reset  # full rebuild
```

The tool resolves the RAG node label from `inventory.json` for logging, then POSTs the batch of changed documents to `{RAG_URL}/index`.

### Data Flow Summary

1. **sync_rag.py** collects `.md`/`.yaml`/`.py` files from repos and wiki via SSH.
2. Text is redacted, hashed, and diffed against the local hash cache.
3. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
4. raphael-rag embeds each document chunk using `BAAI/bge-small-en-v1.5` (384-dim).
5. Vectors are upserted into the `homelab_knowledge` Qdrant collection.
6. At query time, the assistant sends a search request; raphael-rag embeds the query and returns top-k semantic matches.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Qdrant** | An open-source vector similarity search engine. Stores embeddings and finds the nearest vectors to a query. |
| **BGE** | BAAI General Embedding — a family of embedding models from the Beijing Academy of AI. `bge-small-en-v1.5` is a lightweight English model producing 384-dim vectors. |
| **fastembed** | A Python library for running embedding models locally without heavy dependencies like PyTorch. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors.

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:34 PM EST.*
