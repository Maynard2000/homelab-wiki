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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the tier.
3. **Short-prompt heuristic** — ≤ 4 words with no known target → CHAT.
4. **LLM fallback** — A 2.5-second-timeout call to `qwen2.5-3b-instruct` via `ROUTER_URL` classifies the prompt.
5. **Default** — Falls back to STRATEGY if strategy keywords match, otherwise CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast, role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures across cluster |
| `cluster_uptime` | Uptime and 1-min load average across nodes |
| `read_inventory` | List all cluster machines, IPs, OS, RAM, GPUs |
| `discover_nodes` | Discover new nodes on the network |
| `hardware_inventory` | Hardware specs for cluster nodes |
| `inspect_docker` | Read-only Docker inspection on a specific node |
| `du_disk_usage` | Disk usage analysis |
| `update_topology_cfg` | Track/edit node services, mounts, alert thresholds |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | Graph-augmented RAG: index symbols/imports, return ranked snippets |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `read_file` | Read local text/Markdown/YAML/Python files |
| `repo_map` | Full file list, AST functions/routes, config keys |
| `git_sync` | Stage, commit, tag, and push (refuses file deletions) |
| `scout_and_surgery` | Multi-file code surgery |
| `scan_source_directories` | Scan source trees for analysis |
| `find_tool` | Locate tools in the registry |
| `create_tool` | Scaffold a new tool module |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Query the vector store for relevant documents |
| `sync_rag` | Sync documents (including OtterWiki) to Qdrant on every commit |
| `remember_fact` | Persist a fact to long-term memory |
| `search_history` | Search past conversation/tool history |
| `save_skill` | Append a validated runbook to `SKILLS.md` |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_manage` | Move, rename, delete pages or trigger re-index |
| `wiki_search` | Search wiki content |
| `curate_wiki` | Curate and organize wiki pages |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search` | Public web search for docs/releases/troubleshooting |
| `fetch_url` | Extract readable text from an HTTP/HTTPS URL |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on `agx-orin` |

### Service & Output Management

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart allowlisted service (`raphael-web`) with confirmation |
| `read_output` | Read spooled command logs from `/tmp/raphael_out/` |
| `search_output` | Search spooled output logs |
| `reset_sandbox` | Reset the sandbox environment |
| `stage_netboot` | Stage network boot artifacts |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) is deployed via `deploy_ai_master.yml`. It binds to `127.0.0.1` on `raphael_port`, meaning only local processes (or a reverse proxy) can reach it. The systemd unit ensures crash recovery with a 3-second restart delay.

### TTS Pipeline (`thinkpad-p53`)

Deployed by `deploy_raphael_tts_ubuntu.yml`, the TTS server runs on `thinkpad-p53` using **Piper** with the `en_US-amy-medium` voice model. Dependencies include `ffmpeg`, `espeak-ng`, and `yt-dlp`. The service installs to `/opt/raphael-tts` with the voice model in `/opt/piper`.

### AST Repo Mapper (`orin-nano`)

Deployed by `deploy_mapper.yml`, the `raphael-mapper` service runs on `orin-nano` at port **8003**. It provides AST-based repository analysis and web contract mapping. It runs under a dedicated `raphael` system user (nologin shell) with its own Python venv at `/opt/raphael-mapper`.

### Data Flow

1. User prompt arrives at the FastAPI control plane on `ai-master`.
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY).
3. The appropriate LLM backend processes the prompt and may invoke tools.
4. Tools execute via SSH to cluster nodes, local file I/O, or HTTP calls to services like the mapper (port 8003) or TTS server.
5. Results are spooled to `/tmp/raphael_out/` and returned to the user.
6. `sync_rag` keeps Qdrant in sync with OtterWiki and document changes on every commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:25 AM EST.*
