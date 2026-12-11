# Raphael Tool Registry

## Overview

The Raphael Tool Registry is the complete catalogue of callable tools available to the Raphael AI control plane. Each tool is a Python module in `~/lab-runner/tools/` exposing a `run()` function that Raphael can invoke during conversation. The registry spans infrastructure auditing, cluster monitoring, code surgery, knowledge management, and web search — all wired through a FastAPI control plane on `ai-master` and routed by a tier-classification system.

The control plane runs as a **user-level systemd service** (`raphael.service`) managed by the `ai-master.yml` Ansible playbook. It launches via:

```
ExecStart={{ runner_dir }}/.venv/bin/uvicorn web:app --host 127.0.0.1 --port {{ raphael_port }}
```

The service is configured with `Restart=always` / `RestartSec=3`, runs under the `ctrl_user` account, and is enabled at boot via `default.target`. Retired services (Hermes, SkillClaw) are explicitly disabled and stopped by the same playbook.

---

## Tier Routing (`router_triage.py`)

Before any tool fires, `router_triage.py` classifies the user prompt into one of three tiers:

| Tier | Trigger Examples | Backend Model |
|------|-----------------|---------------|
| CHAT | Greetings, short replies | `qwen2.5-3b-instruct` |
| CODE | Status checks, git ops, single-file scripts | 14B (z170n) |
| STRATEGY | Architecture, Ansible, multi-file surgery | 32B (agx-orin) |

Routing logic follows a strict cascade:

1. **Explicit overrides** — `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY. Prompts ≥ 601 characters auto-escalate to STRATEGY.
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force their respective tiers.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5-second timeout and `max_tokens: 6` to extract a single-word classification.
4. **Default** — Falls back to STRATEGY if strategy triggers are found, otherwise CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `cluster_health.py` | Role-aware health check across all nodes |
| `cluster_temps.py` | CPU/GPU temperatures (°C) across cluster |
| `cluster_uptime.py` | Uptime and 1-min load average |
| `audit_node.py` | Read-only baseline + disk audit per node |
| `check_docker.py` | Docker service + container status |
| `inspect_docker.py` | SSH-based Docker inspection on target node |
| `hardware_inventory.py` | Hardware specs from inventory.json |
| `read_inventory.py` | List all cluster machines, IPs, OS, GPUs |
| `discover_nodes.py` | Network discovery of cluster nodes |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `grep_repo.py` | Regex search across homelab-iac or lab-runner |
| `repo_map.py` | AST functions, routes, config keys of a repo |
| `code_audit_indexer.py` | Graph-augmented RAG for file patching |
| `scout_and_surgery.py` | Multi-file code surgery workflow |
| `git_sync.py` | Stage, commit, tag, push (non-destructive) |
| `read_file.py` | Read local text/YAML/Python files |
| `read_output.py` | Read spooled command logs in `/tmp/raphael_out/` |
| `search_output.py` | Search spooled output files |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search.py` | Vector search against Qdrant knowledge base |
| `sync_rag.py` | Sync documents to RAG index (incl. OtterWiki) |
| `remember_fact.py` | Persist a fact to long-term memory |
| `search_history.py` | Search past conversation history |
| `save_skill.py` | Append validated runbook to SKILLS.md |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read.py` | List or read Markdown pages on wiki.home |
| `wiki_write.py` | Create/update a page and commit to Git |
| `wiki_search.py` | Search wiki pages |
| `wiki_manage.py` | Move, delete, or trigger Qdrant re-index |
| `curate_wiki.py` | Curate and organize wiki content |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search.py` | Public web search for docs/releases |
| `fetch_url.py` | Extract readable text from an HTTP URL |
| `vision_analyze.py` | Image analysis via Qwen2.5-VL-7B on agx-orin |

### Operations & Deployment

| Tool | Purpose |
|------|---------|
| `restart_service.py` | Restart allowlisted services (requires confirmation) |
| `reset_sandbox.py` | Reset sandbox environment |
| `stage_netboot.py` | Stage PXE netboot for provisioning |
| `update_topology_cfg.py` | Edit node roles, services, alert thresholds |
| `du_disk_usage.py` | Disk usage analysis |
| `scan_source_directories.py` | Scan source trees for patterns |
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Locate tools by name/description |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) binds to `127.0.0.1` on the configured `raphael_port`. It is deployed by `deploy_ai_master.yml` which installs the systemd unit, creates the virtual environment, and ensures the service starts at boot.

### TTS Pipeline (`thinkpad-p53`)

Deployed via `deploy_raphael_tts_ubuntu.yml` to `thinkpad-p53`. Installs Piper TTS with the `en_US-amy-medium` voice model, plus `ffmpeg`, `yt-dlp`, and `espeak-ng` for audio processing. Runs from `/opt/raphael-tts`.

### AST Repo Mapper (`orin-nano`)

Deployed via `deploy_mapper.yml` to `orin-nano` on port **8003**. Runs as a system service under the `raphael` user from `/opt/raphael-mapper`. Provides the `repo_map` tool's backend for AST analysis and web contract extraction.

### Data Flow

1. User message arrives at the FastAPI control plane.
2. `router_triage.py` classifies the tier and selects the backend model.
3. The model generates a response, potentially invoking one or more tools.
4. Tool modules execute via SSH to cluster nodes or locally on `ai-master`.
5. Results are spooled to `/tmp/raphael_out/` and returned to the model for synthesis.
6. `sync_rag.py` indexes new/changed documents into Qdrant on every commit (including OtterWiki and deleted paths).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | `repo_map.py` and `code_audit_indexer.py` parse Python ASTs to find functions, routes, and imports without executing code |
| **RAG** | Retrieval-Augmented Generation | `rag_search.py` and `sync_rag.py` let Raphael query a vector database

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:40 AM EST.*
