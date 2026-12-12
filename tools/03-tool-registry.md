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
| CODE | Status checks, git ops, single-file scripts | 14B (`z170n`) |
| STRATEGY | Architecture, Ansible, multi-file surgery | 32B (`agx-orin`) |

Routing logic follows a strict cascade:

1. **Explicit overrides** — `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY. Prompts ≥ 601 characters auto-escalate to STRATEGY.
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the tier.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout. The model returns exactly one word: CHAT, CODE, or STRATEGY.
4. **Default** — Falls back to STRATEGY if strategy keywords are found; otherwise defaults to CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

These tools are read-only and safe to invoke at any tier.

| Tool | Purpose |
|------|---------|
| `audit_node` | OS/package/service baseline + disk audit on a target node |
| `check_docker` | Docker service status and running containers across all nodes |
| `cluster_health` | Fast, role-aware health check across all cluster nodes |
| `cluster_temps` | CPU and GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `read_inventory` | List all known cluster machines, IPs, OS, hardware, RAM, GPUs |
| `hardware_inventory` | Hardware spec discovery |
| `discover_nodes` | Discover new nodes on the network |
| `inspect_docker` | Read-only Docker inspection over SSH on a specific node |
| `du_disk_usage` | Disk usage analysis |

### Code & Repository Operations

These tools enable Raphael to read, search, and surgically modify code.

| Tool | Purpose |
|------|---------|
| `read_file` | Read a local text/Markdown/YAML/Python file |
| `read_output` | Read a line range from a spooled command log in `/tmp/raphael_out/` |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `repo_map` | Inspect file list, Python AST functions/routes, web contracts, config keys |
| `code_audit_indexer` | Graph-augmented RAG: index a source file with symbol/import/reference graph |
| `git_sync` | Non-destructively stage, commit, tag, and push changes |
| `scout_and_surgery` | Multi-file code surgery workflow |
| `scan_source_directories` | Scan source directories for analysis |

### Knowledge & Memory

Tools for persistent knowledge management and retrieval.

| Tool | Purpose |
|------|---------|
| `rag_search` | Search the RAG (Retrieval-Augmented Generation) vector store |
| `sync_rag` | Sync documents to Qdrant vector DB (includes OtterWiki, handles deleted paths) |
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_write` | Create or update a Markdown page and commit to Git |
| `wiki_search` | Search wiki pages |
| `wiki_manage` | Move/rename/delete wiki pages or trigger Qdrant re-index |
| `remember_fact` | Persist a fact for future recall |
| `search_history` | Search conversation/tool history |
| `save_skill` | Append a validated runbook to `SKILLS.md` |
| `curate_wiki` | Curate and organize wiki content |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search` | Search the public web for documentation, releases, troubleshooting |
| `fetch_url` | Fetch and extract readable plain text from an HTTP/HTTPS URL |
| `vision_analyze` | Analyze images/screenshots using Qwen2.5-VL-7B on `agx-orin` |

### Mutation & Deployment

These tools change system state and require explicit confirmation.

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart an allowlisted service (e.g., `raphael-web`) after patches |
| `reset_sandbox` | Reset the sandbox environment |
| `stage_netboot` | Stage a network boot configuration |
| `update_topology_cfg` | Track/add/remove node services, mounts, alert thresholds |
| `create_tool` | Scaffold a new tool module |
| `find_tool` | Locate an existing tool by name or capability |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) is deployed via the `deploy_ai_master.yml` Ansible playbook. It binds to `127.0.0.1` on `raphael_port` (localhost only — external access is proxied). The systemd unit ensures the service restarts on failure with a 3-second delay.

### TTS Pipeline (`thinkpad-p53`)

The `deploy_raphael_tts_ubuntu.yml` playbook deploys a Piper-based text-to-speech server on `thinkpad-p53`. It installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and downloads the `en_US-amy-medium` ONNX voice model from HuggingFace into `/opt/piper`. The service runs under `/opt/raphael-tts`.

### AST Repo Mapper (`orin-nano`)

The `deploy_mapper.yml` playbook deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano` at port `8003`. It creates a dedicated `raphael` system user, sets up a Python venv in `/opt/raphael-mapper`, and runs as a systemd service (`raphael-mapper`).

### Data Flow

1. User prompt arrives at the FastAPI control plane on `ai-master`.
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY).
3. The appropriate LLM backend processes the prompt and may invoke tools.
4. Tool modules execute via `run()`, returning structured results.
5. Results flow back through the control plane to the user.
6. `sync_rag` keeps the Qdrant vector store current on every commit, including OtterWiki content and deleted document paths.

---

##

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:57 AM EST.*
