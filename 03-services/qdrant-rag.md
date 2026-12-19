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

raphael-rag uses the **BAAI/bge-small-en-v1.5** model via the `fastembed` library. This produces **384-dimensional** vectors. The model cache is stored at `/opt/raphael-rag/cache` (set via the `FASTEMBED_CACHE_PATH` environment variable). A special query prefix — `"Represent this sentence for searching relevant passages: "` — is prepended to search queries to improve retrieval accuracy, following the BGE model's recommended usage pattern.

### Qdrant Collection

The single collection is named **`homelab_knowledge`**. It is created automatically on startup if it does not already exist, configured with:

| Setting | Value |
|---|---|
| Vector size | 384 |
| Distance metric | Cosine |
| Collection name | `homelab_knowledge` |

### API Endpoints

The FastAPI app exposes two primary endpoints:

- **`POST /index`** — accepts a JSON body with a list of `DocItem` objects (each containing `source`, `path`, `text`) and an optional `reset` flag. When `reset` is true, the collection is cleared before re-indexing.
- **`POST /search`** — accepts a search query, embeds it with the BGE query prefix, and returns the most similar documents from the collection.

### Sync Pipeline (`sync_rag.py`)

The sync tool runs on the **lab-runner** and collects documents from three sources:

| Source | Method |
|---|---|
| `homelab-iac` repo | Local filesystem scan |
| `lab-runner` repo | Local filesystem scan |
| OtterWiki (`wiki.home`) | SSH remote scan |

It only processes files with extensions `.md`, `.yaml`, `.yml`, and `.py`, skipping directories like `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`. Each document's text is redacted (via `redact_text`) before indexing. A SHA-256 hash cache (`~/.cache/raphael_rag_hashes.json`) tracks which documents have changed, so only new or modified files are sent to the `/index` endpoint. Deleted files are detected and removed from the collection.

The `RAG_URL` is resolved from `config.py` (defaulting to `http://agx-orin.home:8002`), and the sync tool can identify the RAG node's hostname from the lab-runner inventory.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Qdrant | 6333 | HTTP |
| raphael-rag | 8002 | HTTP |

### Ansible Playbooks

Deployment is handled by the **`deploy-orin-rag.yml`** playbook in the `homelab-iac` repository. This playbook provisions the raphael-rag application on the Orin host, including the FastAPI server script, the fastembed model cache, and the Qdrant client configuration. The Qdrant port is parameterized via the `{{ qdrant_port }}` variable.

The **`migrate-tier0-to-orin-nano.yml`** playbook also contains raphael-rag deployment logic, reflecting a migration path where the RAG sidecar was moved to or co-deployed alongside the Orin Nano tier-0 services.

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `RAG_URL` | `http://agx-orin.home:8002` | raphael-rag API endpoint |
| `FASTEMBED_CACHE_PATH` | `/opt/raphael-rag/cache` | Embedding model cache |
| `ORIN_HOST` | `agx-orin.home` | Orin hostname |

### Data Flow Summary

1. **sync_rag.py** collects and hashes documents from repos and wiki.
2. Changed documents are POSTed to `http://agx-orin.home:8002/index`.
3. raphael-rag embeds each document using BAAI/bge-small-en-v1.5.
4. Embeddings are upserted into the `homelab_knowledge` Qdrant collection.
5. At query time, the Raphael assistant sends a search request to `/search`, which returns semantically relevant passages for LLM context injection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a knowledge base, improving factual accuracy and grounding. |
| **Vector DB** | A database optimized for storing and querying high-dimensional vector embeddings, enabling similarity search. |
| **Qdrant** | The open-source vector database used here to store and search document embeddings. |
| **FastAPI** | A modern Python web framework used to build the raphael-rag API. |
| **Sidecar** | A companion service deployed alongside a main application (here, alongside the LLM inference server on Orin). |
| **Embedding** | A numerical vector representation of text that captures semantic meaning, enabling similarity comparison. |
| **BAAI/bge-small-en-v1.5** | A lightweight embedding model from the Beijing Academy of AI, producing 384-dimensional vectors optimized for English text retrieval. |
| **Cosine distance** | A similarity metric measuring the angle between two vectors; lower values mean more similar documents. |
| **fastembed** | A Python library providing efficient, local embedding generation without requiring heavy ML frameworks. |
| **SHA-256** | A cryptographic hash function used here to detect file changes between sync runs. |
| **Ansible playbook** | A YAML-based automation script defining deployment steps for infrastructure. |
| **OtterWiki** | A lightweight wiki engine used in the homelab; its Markdown pages are indexed into the RAG knowledge base. |
| **lab-runner** | The homelab node responsible for running automation tasks, including the RAG sync pipeline. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:32 AM EST.*
