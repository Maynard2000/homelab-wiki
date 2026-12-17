# Qdrant Vector DB & raphael-rag

## Purpose & Architecture

Qdrant and **raphael-rag** form the retrieval-augmented generation (RAG) backbone of the homelab. Qdrant is an open-source vector similarity search engine that stores document embeddings for fast semantic lookup. raphael-rag is a FastAPI sidecar application that handles document ingestion, embedding generation, and semantic search. Together they give the Raphael assistant access to a searchable knowledge base drawn from the homelab's infrastructure-as-code repositories and the OtterWiki instance.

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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended asymmetric encoding strategy.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on first startup by `ensure_collection()` with these parameters:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints & Request Models

The FastAPI app exposes two primary endpoints:

- **`/index`** — accepts an `IndexReq` body containing a list of `DocItem` objects (each with `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is wiped before re-indexing.
- **`/search`** — accepts a `SearchReq` body for semantic queries against the collection.

### Document Sources

`sync_rag.py` collects documents from three origins:

| Source | Location | File Types |
|---|---|---|
| homelab-iac | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| lab-runner | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| OtterWiki | `wiki.home` via SSH | `.md` |

Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Specific files like `inventory.json` and `static/sw.js` are also excluded. All document text passes through `redact_text()` before indexing to strip secrets.

### Incremental Sync & Hash Cache

To avoid re-embedding unchanged files, `sync_rag.py` maintains a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Each document's text is hashed (first 16 hex characters used as the digest). Only documents whose digest differs from the cached value — or that are new — are sent to the `/index` endpoint. Stale documents (keys present in the previous hash cache but absent from the current collection) are identified and removed. A full reset is available via the `reset` flag, which bypasses the cache entirely.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant is bound to localhost only — it is never exposed to the network. raphael-rag is reachable on the Orin's LAN address at port 8002.

### Environment Variables

The `RAG_URL` in `config.py` defaults to `http://{ORIN_HOST}:8002`, where `ORIN_HOST` resolves to `agx-orin.home`. This is the URL that `sync_rag.py` targets when posting documents to the `/index` endpoint.

### Ansible Playbooks

Deployment is managed through the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook templates the `server.py` file onto the Orin host, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` at deploy time. The playbook also handles the Qdrant client connection string, ensuring it points to the correct local port.

A separate **`migrate-tier0-to-orin-nano.yml`** playbook exists for migrating services between Orin-class hardware. It contains the same raphael-rag server template, demonstrating that the RAG stack can be redeployed to a different node by changing the target host and port variables.

### Sync Execution

`sync_rag.py` is invoked as a tool from the lab-runner's tool system. It runs locally on the lab-runner node, collects documents via filesystem traversal and SSH (for OtterWiki), computes hashes, and POSTs the delta to raphael-rag. The tool is labeled `sync_rag` with the description: *"Rebuild or incrementally update the Qdrant RAG index from homelab-iac, lab-runner, and OtterWiki (wiki.home), skipping unchanged files."*

### Node Label Resolution

The helper function `_rag_node_label()` resolves the RAG host's human-readable name by cross-referencing the `RAG_URL` hostname against `~/lab-runner/inventory.json`. This provides a friendly `hostname (IP)` label in logs and tool output.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded in retrieved documents rather than relying solely on training data. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used to fetch OtterWiki documents. |
| **BGE** | BAAI General Embedding — a family of text embedding models from the Beijing Academy of AI Intelligence. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; 0 means identical direction, 1 means orthogonal. |
| **Sidecar** | A lightweight companion service deployed alongside another service to extend its capabilities. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (e.g., YAML playbooks). |
| **FastAPI** | A modern Python web framework for building APIs, used here for the raphael-r

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:40 PM EST.*
