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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force their tier.
3. **LLM fallback** — Short prompts with no keywords are sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5-second timeout and `max_tokens: 6`. The model replies with a single tier word.
4. **Default** — If the LLM call fails or returns nothing useful, the prompt defaults to CODE (or STRATEGY if strategy keywords are present).

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only OS/package/disk audit on a target node |
| `check_docker` | Docker service status + running containers across all nodes |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures in °C across cluster |
| `cluster_uptime` | Uptime and 1-min load average across cluster |
| `read_inventory` | List all cluster machines, IPs, OS, RAM, GPUs |
| `hardware_inventory` | Hardware spec discovery |
| `discover_nodes` | Auto-discover new cluster nodes |
| `inspect_docker` | Read-only Docker inspection on a specific node via SSH |
| `du_disk_usage` | Disk usage breakdown |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | Graph-augmented RAG: index symbols/imports, return ranked snippets for patching |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `read_file` | Read local text/Markdown/YAML/Python files |
| `repo_map` | Full file list, AST functions/routes, web contracts, config keys |
| `git_sync` | Non-destructive stage, commit, tag, and push (refuses deletions) |
| `scout_and_surgery` | Multi-file code surgery |
| `scan_source_directories` | Scan source trees for patterns |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Retrieve-augmented generation search over indexed knowledge |
| `sync_rag` | Sync documents (including OtterWiki) to Qdrant vector store |
| `remember_fact` | Persist a fact to long-term memory |
| `search_history` | Search past conversation/tool history |
| `save_skill` | Append a validated runbook to `SKILLS.md` |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_manage` | Move, rename, delete pages or trigger Qdrant re-index |
| `wiki_search` | Search wiki content |
| `curate_wiki` | Automated wiki curation |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search` | Public web search for docs, releases, troubleshooting |
| `fetch_url` | Extract readable plain text from an HTTP/HTTPS URL |
| `vision_analyze` | Analyze images/screenshots via Qwen2.5-VL-7B on `agx-orin` |

### Operations & Safety

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart allowlisted service (`raphael-web`) with confirmation gate |
| `reset_sandbox` | Reset sandbox environment |
| `stage_netboot` | Stage network boot artifacts |
| `update_topology_cfg` | Edit node roles, services, mounts, alert thresholds |
| `create_tool` | Scaffold a new tool module |
| `find_tool` | Locate a tool by name or capability |
| `read_output` | Read spooled command logs from `/tmp/raphael_out/` |
| `search_output` | Search spooled output logs |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web:app`) binds to `127.0.0.1` on `raphael_port` (localhost only — external access goes through a reverse proxy). It is deployed by `deploy_ai_master.yml` which copies the systemd unit, creates the virtual environment, and installs dependencies.

### TTS Pipeline (`thinkpad-p53`)

Deployed by `deploy_raphael_tts_ubuntu.yml` to the `thinkpad-p53` node. Installs Piper TTS with the `en_US-amy-medium` voice model, plus `ffmpeg`, `yt-dlp`, and `espeak-ng` for audio processing. Runs from `/opt/raphael-tts` under user `maynard`.

### AST Repo Mapper (`orin-nano`)

Deployed by `deploy_mapper.yml` to `orin-nano` on port **8003**. Runs as a system service (`raphael-mapper`) under a dedicated `raphael` system user (nologin shell). Provides AST-level code indexing that `code_audit_indexer` and `repo_map` consume.

### Data Flow

1. User message arrives at the FastAPI control plane.
2. `router_triage.py` classifies the tier → selects backend model.
3. The model decides which tools to call (function-calling).
4. Tool modules execute via `run()`, returning structured results.
5. Results are fed back to the model for final response generation.
6. RAG tools (`rag_search`, `sync_rag`) interface with Qdrant for vector similarity search over indexed documentation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | Tree representation of code structure; `repo_map` and `code_audit_indexer` parse ASTs to find

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:58 PM EST.*
