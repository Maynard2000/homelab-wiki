# Service Deep-Dive: Qdrant Vector DB & Raphael-RAG

## Overview

The Raphael RAG stack gives the LLM semantic memory over the homelab. It pairs a **Qdrant** vector database (Docker container) with a **Raphael-RAG** FastAPI sidecar that handles document chunking, embedding generation, indexing, and deduplicated search. Together they let Raphael answer questions by retrieving the most relevant chunks from every `.md`, `.yaml`, `.yml`, and `.py` file across the `homelab-iac`, `lab-runner`, and **OtterWiki** repositories.

---

## What Is Installed & Configured

| Component | Host (`IP`) | Port |
|---------|-------------|------|
| Qdrant Vector DB | `agx-orin` (`192.168.1.128`) | `6333` |
| Raphael-RAG Sidecar | `agx-orin` (`192.168.1.128`) | `8002` |
| Sync Client (`sync_rag.py`) | `ai-master` | — |

**Storage paths on `agx-orin`:**

- `/opt/raphael-rag/qdrant_storage` — Qdrant persistent volume
- `/opt/raphael-rag/server.py` — FastAPI sidecar source
- `/opt/raphael-rag/cache` — FastEmbed model cache
- `/opt/raphael-rag/venv` — Python virtualenv

**Client-side cache on `ai-master`:**

- `~/.cache/raphael_rag_hashes.json` — SHA-256 hash map for incremental sync

> **Note:** The canonical `deploy-orin-rag.yml` targets `hosts: agx-orin`. `config.py` defaults `RAG_URL` to `http://{ORIN_HOST}:8002` (`192.168.1.128`). Legacy playbooks (`deploy_rag.yml`, `migrate-tier0-to-orin-nano.yml`) targeting `orin-nano` are superseded.

---

## What Each Component Does

### Qdrant Vector Database

Qdrant runs as a Docker container named `raphael-qdrant` with `--restart unless-stopped`. It stores **384-dimensional vectors** using cosine distance in a collection called `homelab_knowledge`. The container maps host port `6333` to the internal Qdrant API and bind-mounts `/opt/raphael-rag/qdrant_storage` → `/qdrant/storage` so vectors survive container restarts.

### Raphael-RAG FastAPI Sidecar

The sidecar (`server.py`) is a Python FastAPI app served via Uvicorn on port `8002`. It exposes two main endpoints:

- **`POST /index`** — Accepts a batch of `DocItem` objects (source, path, text), chunks them (500-token windows with 150-token overlap), embeds each chunk via **FastEmbed** using the `BAAI/bge-small-en-v1.5` model, and upserts the resulting 384-dim vectors into Qdrant. It also accepts a `deleted` list to remove stale vectors by source+path filter, and a `reset` flag to wipe and rebuild the collection.
- **`POST /search`** — Takes a query string, prepends the BGE query prefix (`"Represent this sentence for searching relevant passages: "`), embeds it, then runs a cosine-similarity search against Qdrant. Returns the top-k matching chunks with source attribution. Optional filters allow narrowing by `source`, `status`, `project`, or `target_hw`.

The sidecar connects to Qdrant over `http://localhost:6333` (same host, no network hop).

### Sync Client (`sync_rag.py`)

This is a tool on `ai-master` (the lab-runner brain). It:

1. **Collects documents** from three sources: `homelab-iac` (local), `lab-runner` (local), and **OtterWiki** (fetched via SSH from `WIKI_HOST`, reading `/opt/otterwiki/app-data/repository`).
2. **Hashes each file** with SHA-256 (first 16 hex chars) and compares against `~/.cache/raphael_rag_hashes.json`.
3. **Sends only changed or new files** to `POST /index` on the RAG sidecar. Deleted files are sent in a `deleted` list so Qdrant vectors are pruned.
4. **Skips** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage` directories. Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed.

---

## How It Is Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy-orin-rag.yml` (targeting `agx-orin`) performs these steps:

1. Creates directory structure under `/opt/raphael-rag/` (root, `qdrant_storage`, `cache`).
2. Runs the `qdrant/qdrant:latest` Docker container with port mapping `6333:6333` and NVMe-backed volume.
3. Creates a Python venv at `/opt/raphael-rag/venv`.
4. Installs `fastapi`, `uvicorn[standard]`, `qdrant-client`, and `fastembed` into the venv.
5. Writes `server.py` and notifies a handler to restart the `raphael-rag.service` systemd unit.

### Data Flow

```
ai-master (sync_rag.py)
  │  SSH → OtterWiki repo
  │  Local → homelab-iac, lab-runner
  │
  ├─ POST /index ──→ agx-orin:8002 (RAG Sidecar)
  │                       │
  │                       ├─ Chunk & embed (FastEmbed, BGE-small)
  │                       ├─ Upsert vectors ──→ localhost:6333 (Qdrant)
  │                       │
  ├─ POST /search ──→ agx-orin:8002 (RAG Sidecar)
  │                       │
  │                       ├─ Embed query ──→ localhost:6333 (Qdrant)
  │                       └─ Return top-k chunks
```

### Recent Enhancements (from Git history)

- **Incremental sync with deletion support** — `sync_rag.py` now sends deleted document paths to the `/index` endpoint, ensuring Qdrant stays clean when files are removed.
- **OtterWiki inclusion** — The sync client now pulls wiki markdown from the OtterWiki repository on `WIKI_HOST` and indexes it alongside the IaC repos.
- **Lesson-aware search** — `rag_search` prepends matching `docs/LESSONS.md` entries when verified lessons exist, and fast-paths OOM, incident, and lesson queries directly to RAG/tools via `capability_gate`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant document chunks from a vector DB, then inject them into the LLM prompt so answers are grounded in real homelab data instead of hallucinated. |
| **API** | Application Programming Interface | The HTTP contract (`/index`, `/search`) that lets `sync_rag.py` and the LLM interact with the RAG sidecar without knowing its internals. |
| **SHA-256** | Secure Hash Algorithm 256-bit | Used to fingerprint file contents so only changed files are re-indexed, saving time and compute on every sync. |
| **NVMe** | Non-Volatile Memory Express | Qdrant's storage is bind-mounted to NVMe on the AGX Orin for fast random-access reads during vector similarity search. |
| **SSH

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:29 PM EST.*
