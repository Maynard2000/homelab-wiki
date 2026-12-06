# Triage, Tool Loop & Incremental RAG Pipeline

## Overview

This page documents the three interconnected subsystems that form the backbone of Raphael's request-handling architecture: the **tier triage classifier**, the **tool execution loop**, and the **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, executed with the appropriate tools, and kept in sync with the latest knowledge base.

---

## 1. Tier Triage Classifier (`router_triage.py`)

### What It Does

The triage classifier is the first gate every incoming prompt passes through. It assigns exactly one tier—**CHAT**, **CODE**, or **STRATEGY**—which determines which downstream model handles the request.

| Tier | Target Model | Use Case |
|------|-------------|----------|
| CHAT | Qwen 2.5-3B (fast) | Greetings, acknowledgments, simple conversation |
| CODE | 14B / Tactician | Single-file scripts, shell commands, syntax fixes, git operations |
| STRATEGY | 32B/35B / Strategist | Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis |

### Classification Logic (Ordered)

The `classify_tier()` function uses a cascading decision chain:

1. **Explicit mentions** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY
2. **Prompt length** — ≥ 601 characters → STRATEGY (long prompts imply complexity)
3. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" → STRATEGY
4. **Tool keyword triggers** — "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "log", "restart", "deploy", "git", "discover", "service", "node", "gpu", "display", "result", "detail", "show", "output", "list" → CODE
5. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The system prompt instructs the model to reply with only one word.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, a secondary keyword check defaults to STRATEGY or CODE.

### Deployment

- **Service**: `raphael-router.service` on port **8085** (defined in `profile_infra.yaml`)
- **Host**: Orin Nano (memory-rag-host)
- **Model served**: `qwen2.5-3b-instruct` — chosen for speed and low latency on edge hardware
- **Config**: `ROUTER_URL` imported from `config.py`

---

## 2. Tool Loop & Git Sync (`git_sync.py`)

### What It Does

The tool loop executes actions on behalf of the user after triage routes the request. The `git_sync` tool is one such action—it stages, commits, and pushes changes in allowed repositories, then triggers an incremental RAG re-index.

### Allowed Repositories

| Repo Name | Local Path |
|-----------|-----------|
| `raphael` | `~/lab-runner` |
| `homelab-iac` | `~/homelab-iac` |

### Execution Flow

1. Validates the repo name against `ALLOWED_REPOS` and confirms `.git` exists
2. Runs `git add .` in the target directory
3. Checks `git diff --cached --quiet` — if no staged changes, returns early
4. Commits with the provided message (defaults to "Update via Raphael")
5. Pushes to remote with a 15-second timeout
6. **Calls `sync_rag.run(reset=False)`** to incrementally update the RAG index with any changed files

This last step is critical—it ensures the knowledge base never drifts from the canonical Git state.

---

## 3. Incremental RAG Pipeline (`sync_rag.py` + `deploy-orin-rag.yml`)

### What It Does

The RAG (Retrieval-Augmented Generation) pipeline keeps a vector database of all canonical project files so the LLM can retrieve relevant context during inference. The sync tool performs **incremental updates**—only files whose content has changed are re-indexed.

### Server-Side (Orin Nano)

Deployed via the Ansible playbook `deploy-orin-rag.yml`:

| Component | Port | Systemd Unit | Purpose |
|-----------|------|-------------|---------|
| Qdrant | 6333 | `qdrant.service` | Vector database |
| Raphael RAG | 8002 | `raphael-rag.service` | FastAPI sidecar for indexing/search |

The RAG sidecar is a FastAPI app that:
- Uses `BAAI/bge-small-en-v1.5` embeddings (384-dimensional, cosine distance)
- Stores vectors in a Qdrant collection named `homelab_knowledge`
- Auto-creates the collection on startup if it doesn't exist
- Exposes a `POST /index` endpoint accepting batches of documents

### Client-Side (Sync Logic)

The `sync_rag.py` tool runs on the controller node and performs:

1. **File collection** — Walks `~/homelab-iac` and `~/lab-runner`, collecting files with extensions `.md`, `.yaml`, `.yml`, `.py`. Skips directories: `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`. Also skips `inventory.json` and `static/sw.js`.

2. **Hash-based change detection** — Computes a SHA-256 digest (first 16 hex chars) of each file's text content. Compares against a local cache at `~/.cache/raphael_rag_hashes.json`. Only files with changed hashes (or all files on `reset=True`) are queued for indexing.

3. **Batch upload** — Sends changed documents to `http://{ORIN_NANO_HOST}:8002/index` in batches of 15. Each batch is a JSON payload with `docs` (list of `{source, path, text}`) and `reset` flag.

4. **Cache update** — After successful upload, writes the new hash map to disk for the next incremental run.

### Data Flow Summary

```
User Prompt
    │
    ▼
┌─────────────────┐     keyword/length rules
│  router_triage   │──── LLM fallback ────► qwen2.5-3b @ :8085
│  classify_tier() │
└────────┬────────┘
         │ tier = CHAT | CODE | STRATEGY
         ▼
   Route to model tier
         │
         ▼ (if tool invocation needed)
┌─────────────────┐
│   Tool Loop      │
│  (git_sync, etc) │
└────────┬────────┘
         │ on git push
         ▼
┌─────────────────┐     SHA-256 diff
│   sync_rag       │──── batch POST ────► raphael-rag @ :8002
│  incremental     │                        │
└─────────────────┘                        ▼
                                    ┌────────────┐
                                    │   Qdrant   │
                                    │   :6333    │
                                    └────────────┘
```

---

## 4. Service Topology (from `profile_infra.yaml`)

All services run on the Orin Nano (memory-rag-host) and are managed by systemd:

| Service | Port | Unit | Role |
|---------|------|------|------|
| NFS Server | 2049 | `nfs-kernel-server.service` | Shared storage |
| Qdrant | 6333 | `qdrant.service` | Vector DB |
| Raphael STT | 8001 | `raphael-stt.service` | Speech-to-text |
| Raphael RAG | 8002 | `raphael-rag.service` | RAG indexing/search API |
| Raphael Mapper | 8003 | `raphael-mapper.service` | Entity mapping |
| OtterWiki | 8080 | `otterwiki.service` | Wiki frontend |
| Raphael Router | 8085 | `raphael-router.service` | LLM inference (3B triage model) |

---

## 5. Key Design Decisions

- **Deterministic-first triage**: Keyword and length rules fire before any LLM call, keeping latency near-zero for obvious cases.
- **Incremental indexing**: SHA-256 hashing avoids re-embedding unchanged files, saving compute on resource-constrained Orin Nano hardware.
- **Tight coupling of git sync → RAG sync**: Every push automatically triggers a knowledge base update, eliminating stale-context bugs.
- **Batch size of 15**: Balances network overhead against Orin Nano's memory constraints during embedding inference.
- **2.5s timeout on triage LLM**: Ensures the triage step never becomes a bottleneck—if the 3B model is slow, the system falls through to keyword-based defaults.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:28 UTC.*
