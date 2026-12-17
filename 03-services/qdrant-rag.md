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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces 384-dimensional vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via `FASTEMBED_CACHE_PATH`). A query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named `homelab_knowledge`. It is created on first startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Request Models

raphael-rag exposes Pydantic models for its endpoints:

- **`DocItem`** — a single document with `source`, `path`, and `text` fields.
- **`IndexReq`** — a list of `DocItem` objects plus a `reset` boolean flag.
- **`SearchReq`** — a query string for semantic search.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH + remote Python script |

Only files with extensions `.md`, `.yaml`, `.yml`, and `.py` are included. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` are skipped. Each document's text is redacted via `redact_text()` before indexing.

Incremental sync works by maintaining a SHA-256 hash cache at `~/.cache/raphael_rag_hashes.json`. Only documents whose content hash has changed (or that are new) are sent to the `/index` endpoint. Deleted files are detected by comparing previous hashes against the current document set, and stale entries are removed from Qdrant. A `reset=True` flag forces a full re-index.

The wiki collection step SSHes into the wiki host (`WIKI_HOST`, defaulting to `orin-nano.home`) and runs a Python one-liner against `/opt/otterwiki/app-data/repository` to gather all `.md` files as JSON.

### Key Configuration Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag endpoint |
| `WIKI_HOST` | `orin-nano.home` | OtterWiki source host |
| `ORIN_HOST` | `agx-orin.home` | Orin node hostname |

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP (localhost only) |
| raphael-rag | 8002 | HTTP |

Qdrant binds to localhost only — it is never exposed externally. raphael-rag listens on port 8002 and is reachable from the lab-runner and other homelab nodes.

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in `homelab-iac/playbooks/`. This playbook templates the `server.py` file onto the Orin node, substituting variables like `{{ rag_root }}` and `{{ qdrant_port }}` from Ansible inventory. A migration playbook (`migrate-tier0-to-orin-nano.yml`) also contains the raphael-rag server template, reflecting the service's history of being moved between nodes.

### Data Flow Summary

1. **lab-runner** executes `sync_rag.py`, which collects and hashes documents from three sources.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using `BAAI/bge-small-en-v1.5` and upserts vectors into Qdrant's `homelab_knowledge` collection.
4. At query time, the Raphael assistant sends a search request to raphael-rag, which embeds the query, searches Qdrant, and returns semantically relevant passages.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over HTTP. |
| **SHA-256** | Secure Hash Algorithm 256-bit — a cryptographic hash function used here to detect file changes by comparing content digests. |
| **SSH** | Secure Shell — a protocol for encrypted remote command execution, used to fetch wiki documents. |
| **BGE** | BAAI General Embeddings — a family of text embedding models from the Beijing Academy of Artificial Intelligence (BAAI). |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; values range from 0 (identical) to 1 (opposite). |
| **FastAPI** | A modern Python web framework for building APIs, used to serve the raphael-rag endpoints. |
| **Pydantic** | A Python data validation library used to define request/response models in FastAPI. |
| **Sidecar** | A companion service deployed alongside a primary application to extend its capabilities without modifying the main codebase. |
| **Upsert** | A combination of "update" and "insert" — if a document already exists in the vector store, it is updated; otherwise it is inserted. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:16 PM EST.*
