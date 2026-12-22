# Learning Guide: How RAG (Retrieval-Augmented Generation) Works

## 1. Purpose & Architecture

Retrieval-Augmented Generation ([RAG](/06-learning/how-rag-works)) solves a fundamental [LLM](/06-learning/how-rag-works) limitation: the model only knows what's in its training weights. It can't see your homelab's current state, your wiki pages, or your infrastructure files. RAG bridges this gap by **retrieving relevant documents at query time** and injecting them into the prompt, giving the LLM grounded, up-to-date context.

In this homelab, the RAG system serves as a **knowledge sidecar** running on `orin-nano`. It indexes three document sources — `homelab-iac`, `lab-runner`, and `OtterWiki` — into a Qdrant vector database, then exposes a search API that the Raphael agent queries before answering questions.

### High-Level Data Flow

```
Documents (repos + wiki)
        │
        ▼
  sync_rag.py ──► chunk & hash ──► POST /index
        │                              │
        │                        server.py (FastAPI)
        │                              │
        │                     chunk_markdown()
        │                              │
        │                     FastEmbed (BAAI/bge-small-en-v1.5)
        │                              │
        │                     Qdrant (localhost:6333)
        │
  User Query ──► POST /search ──► cosine similarity
        │                              │
        ▼                              ▼
  Top-K chunks injected into LLM prompt
```

The architecture is deliberately **two-process**: a sync client (`sync_rag.py`) that runs on the control node and a server (`server.py`) that runs on `orin-nano` alongside Qdrant. This keeps the embedding model and vector store co-located on the edge device while allowing incremental updates from anywhere on the network.

### Why Not Just One Process?

The control node (where Raphael's agent loop runs) doesn't have a GPU or enough RAM for the embedding model. By splitting the work, `orin-nano` handles the compute-heavy embedding and vector search, while the control node only sends text over HTTP and receives ranked chunks.

## 2. Configuration & Components

### Key Files

| Component | Location | Role |
|-----------|----------|------|
| `sync_rag.py` | `homelab-iac/tools/` | Client: collects, hashes, syncs docs |
| `server.py` | `orin-nano` | FastAPI: indexes, embeds, searches |
| `config.py` | `homelab-iac/` | Defines `RAG_URL`, `WIKI_HOST` |
| `capability_gate.py` | `homelab-iac/` | Ensures `rag_search` is always available |

### Document Sources & Filtering

`sync_rag.py` collects files from three origins:

- **`homelab-iac`** — local repo at `~/homelab-iac`
- **`lab-runner`** — local repo at `~/lab-runner`
- **`OtterWiki`** — remote wiki at `/opt/otterwiki/app-data/repository` (fetched via SSH)

Only files with extensions `.md`, `.yaml`, `.yml`, `.py` are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Sensitive files like `inventory.json` and `static/sw.js` are explicitly excluded. All text passes through `redact_text()` before indexing.

### Incremental Sync via Hash Cache

Each document is hashed with SHA-256 (first 16 hex chars). The hash cache lives at `~/.cache/raphael_rag_hashes.json`. On each sync run:

1. **New or changed files** (hash differs from cache) → queued for indexing
2. **Deleted files** (key in cache but not in current collection) → removed from [Qdrant](/06-learning/how-rag-works)
3. **Unchanged files** → skipped entirely

A `reset=True` flag forces a full re-index (deletes the collection and rebuilds from scratch).

### Embedding Model & Chunking

The server uses **BAAI/bge-small-en-v1.5** via the FastEmbed library, producing 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache`.

The `chunk_markdown()` function splits documents into ~900-character chunks with 140-character overlap. It's markdown-aware: headings are kept with their following content, and short blocks (<90 chars) are merged with adjacent blocks to avoid orphaned fragments.

Each chunk is embedded with a **source prefix** for better retrieval:

```
[homelab-iac/playbooks/deploy.yml]
<actual chunk text>
```

BGE also uses a query prefix at search time: `"Represent this sentence for searching relevant passages: "`.

### Qdrant Collection

The collection is named `homelab_knowledge` with cosine distance. Each point stores:

- **Vector**: 384-dim embedding
- **Payload**: `source`, `path`, `chunk` (index), `hash`, `text`

Point IDs are deterministic MD5 hashes of `"{source}:{path}:{chunk_index}"`, enabling idempotent upserts.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Status, model name, point count |
| `/index` | POST | Upsert docs (or reset + rebuild) |
| `/search` | POST | Query → top-K chunks |

Qdrant itself listens on `localhost:6333` on `orin-nano`. The FastAPI server connects to it locally — no external exposure needed.

### API Request Shapes

**Index request:**
```json
{
  "docs": [
    {"source": "homelab-iac", "path": "README.md", "text": "..."}
  ],
  "reset": false
}
```

**Search request:**
```json
{
  "query": "how to configure wireguard",
  "limit": 5
}
```

### Integration with Raphael Agent

The `capability_gate.py` module ensures `rag_search` is always included in the tool set available to the agent — it's listed in `CORE_GROUNDING_TOOLS` alongside `read_file`, `grep_repo`, and `wiki_search`. This means every agent turn has RAG available without explicit tool selection.

### Running the Sync

The sync is invoked as a tool (`TOOL_NAME = "sync_rag"`) from the agent loop. It:

1. Collects docs from all three sources
2. Compares hashes against the cache
3. POSTs changed docs to `server.py`'s `/index` endpoint
4. Updates the local hash cache

The server resolves the RAG node label from `lab-runner/inventory.json` for logging purposes, matching by IP or hostname.

### Operational Notes

- **No systemd unit shown** — the server runs as a persistent process on `orin-nano` (typically managed via a service file or container)
- **No [GPU](/glossary#gpu) required** — [FastEmbed](/06-learning/how-rag-works) runs CPU-only, suitable for Orin Nano's ARM architecture
- **Redaction** — all document text passes through `redact_text()` before storage, preventing secrets from entering the vector store
- **Deterministic IDs** — re-indexing the same file produces the same point IDs, so upserts replace rather than duplicate

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents at query time and injecting them into an LLM prompt to ground answers in real data |
| **LLM** | Large Language Model — the AI model (e.g., Claude) that generates responses |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for semantic chunking in code-aware RAG |
| **SHA-256** | Secure Hash Algorithm 256-bit — cryptographic hash used to

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:06 AM EST.*
