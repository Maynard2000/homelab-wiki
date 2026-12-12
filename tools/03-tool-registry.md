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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the appropriate tier.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` at `ROUTER_URL` with a 2.5-second timeout and `max_tokens: 6` to classify it.
4. **Default** — Falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures in Celsius across cluster |
| `cluster_uptime` | Uptime and 1-minute load average across nodes |
| `read_inventory` | List all cluster machines, IPs, OS, hardware from `inventory.json` |
| `discover_nodes` | Discover nodes on the network |
| `hardware_inventory` | Hardware specs discovery |
| `inspect_docker` | Read-only Docker inspection over SSH on a target node |
| `du_disk_usage` | Disk usage analysis |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | Graph-augmented RAG audit of source files with symbol/import/reference indexing |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `read_file` | Read local text/Markdown/YAML/Python files |
| `repo_map` | Full file list, AST functions/routes, web contracts, config keys |
| `git_sync` | Non-destructive stage, commit, tag, and push (refuses deletions) |
| `scout_and_surgery` | Multi-file code surgery operations |
| `scan_source_directories` | Scan source directories for analysis |
| `find_tool` | Locate tools in the registry |
| `create_tool` | Create new tools |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Search the RAG knowledge base |
| `sync_rag` | Sync documents to RAG (includes OtterWiki, sends deleted paths) |
| `remember_fact` | Persist facts to memory |
| `search_history` | Search conversation/tool history |
| `save_skill` | Append validated runbooks to `SKILLS.md` |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages in `wiki.home` |
| `wiki_write` | Create/update Markdown pages and commit to Git |
| `wiki_manage` | Move/rename/delete pages or trigger Qdrant re-index |
| `wiki_search` | Search wiki content |
| `curate_wiki` | Curate and organize wiki content |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search` | Search the public web for docs, releases, troubleshooting |
| `fetch_url` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on `agx-orin` |

### Operations & Safety

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart allowlisted service (`raphael-web`) after patches |
| `read_output` | Read line ranges from spooled logs in `/tmp/raphael_out/` |
| `search_output` | Search spooled command output |
| `reset_sandbox` | Reset the sandbox environment |
| `stage_netboot` | Stage network boot configurations |
| `update_topology_cfg` | Track/add/remove node services, mounts, alert thresholds |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) is deployed via `deploy_ai_master.yml`. It binds to `127.0.0.1` on the configured `raphael_port`, meaning it is only reachable locally — external access is proxied through a reverse proxy or the Telegram/Discord bridge.

### TTS Pipeline (`thinkpad-p53`)

Deployed via `deploy_raphael_tts_ubuntu.yml` to `thinkpad-p53`. Installs Piper TTS with the `en_US-amy-medium` voice model, plus `ffmpeg`, `yt-dlp`, and `espeak-ng` for audio processing. Runs at `/opt/raphael-tts` with voice models at `/opt/piper`.

### AST Repo Mapper (`orin-nano`)

Deployed via `deploy_mapper.yml` to `orin-nano` as a systemd service (`raphael-mapper`) on port **8003**. Runs under a dedicated system user `raphael` with a Python venv at `/opt/raphael-mapper`. Provides AST-level code analysis that feeds into `code_audit_indexer` and `repo_map`.

### Data Flow

1. User message arrives → `router_triage.py` classifies tier
2. Tier selects backend model (3B/14B/32B)
3. Model decides which tools to call via function-calling
4. Tool executes `run()` → returns result to model
5. Model synthesizes final response

The harness uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) with a 2-stage stall abort and ticket deduplication for reliability.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|----------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | `repo_map` and `code_audit_indexer` parse Python ASTs to understand code structure without executing it |
| **RAG** | Retrieval-Augmented Generation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:23 AM EST.*
