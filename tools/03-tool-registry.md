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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) short-circuit the LLM call.
3. **LLM fallback** — Short prompts with no keyword match are sent to `qwen2.5-3b-instruct` at `ROUTER_URL` with a 2.5-second timeout and `max_tokens: 6`. The model replies with exactly one tier word.
4. **Default** — If the LLM call fails or returns nothing useful, the prompt falls back to CODE (or STRATEGY if strategy keywords are present).

---

## Tool Catalogue by Domain

### Cluster Monitoring & Health

| Tool | What It Does |
|------|-------------|
| `cluster_health.py` | Role-aware health check across all nodes in `inventory.json` |
| `cluster_temps.py` | CPU/GPU temperatures (°C) across all discovered nodes |
| `cluster_uptime.py` | Uptime and 1-minute load average across all nodes |
| `check_docker.py` | Docker service status and running containers on all nodes |
| `inspect_docker.py` | Read-only Docker inspection on a specific node via SSH |
| `audit_node.py` | Safe read-only baseline and disk audit on a target node |
| `hardware_inventory.py` | Hardware specs from inventory data |
| `read_inventory.py` | List all cluster machines, IPs, OS, RAM, GPUs |
| `discover_nodes.py` | Discover and enumerate cluster nodes |

### Code & Repository Intelligence

| Tool | What It Does |
|------|-------------|
| `code_audit_indexer.py` | Graph-augmented RAG: indexes symbol/import/reference graphs, returns ranked snippets and call-sites for patching |
| `grep_repo.py` | Regex search across `~/homelab-iac` or `~/lab-runner` with context lines |
| `repo_map.py` | Full file list, Python AST functions/routes, web contracts, YAML/JSON config keys |
| `read_file.py` | Read a local text/Markdown/YAML/Python file |
| `scout_and_surgery.py` | Multi-file code surgery workflow |
| `scan_source_directories.py` | Scan source directories for analysis |
| `git_sync.py` | Non-destructive stage, commit, tag, and push (refuses file deletions) |

### Knowledge & Memory

| Tool | What It Does |
|------|-------------|
| `rag_search.py` | Retrieve-augmented search against the vector store |
| `sync_rag.py` | Sync documents (including OtterWiki) and Qdrant on every commit |
| `remember_fact.py` | Persist a fact to long-term memory |
| `search_history.py` | Search conversation/tool history |
| `save_skill.py` | Append a validated multi-step runbook to `SKILLS.md` |

### Wiki Management (`wiki.home`)

| Tool | What It Does |
|------|-------------|
| `wiki_read.py` | List or read Markdown pages on `wiki.home` |
| `wiki_write.py` | Create/update a page and commit to Git |
| `wiki_manage.py` | Move, rename, delete pages, or trigger Qdrant re-index |
| `wiki_search.py` | Search wiki content |
| `curate_wiki.py` | Curate and organize wiki content |

### Web & External

| Tool | What It Does |
|------|-------------|
| `web_search.py` | Public web search for docs, releases, troubleshooting |
| `fetch_url.py` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `vision_analyze.py` | Analyze images via Qwen2.5-VL-7B on `agx-orin` |

### Operations & Deployment

| Tool | What It Does |
|------|-------------|
| `restart_service.py` | Restart allowlisted service (`raphael-web`) after patches |
| `reset_sandbox.py` | Reset the sandbox environment |
| `stage_netboot.py` | Stage netboot/PXE artifacts |
| `update_topology_cfg.py` | Track node services, mounts, alert thresholds on topology |
| `du_disk_usage.py` | Disk usage analysis |
| `read_output.py` | Read spooled command logs from `/tmp/raphael_out/` |
| `search_output.py` | Search spooled output logs |
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Look up tools by name or capability |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) is deployed by `deploy_ai_master.yml`. It binds to `127.0.0.1` on `raphael_port` (localhost only — external access goes through a reverse proxy). The systemd unit ensures the service restarts on failure with a 3-second backoff.

### AST Repo Mapper (`orin-nano`)

Deployed by `deploy_mapper.yml` to `orin-nano` on port `8003` as a system service (`raphael-mapper`). It runs under a dedicated `raphael` system user with a Python venv at `/opt/raphael-mapper/venv`. This service provides the AST analysis and web contract mapping that `repo_map.py` and `code_audit_indexer.py` consume.

### TTS Pipeline (`thinkpad-p53`)

Deployed by `deploy_raphael_tts_ubuntu.yml` to `thinkpad-p53`. It installs Piper TTS with the `en_US-amy-medium` voice model, plus `ffmpeg`, `yt-dlp`, and `espeak-ng` for audio processing. The service lives at `/opt/raphael-tts` with Piper at `/opt/piper`.

### Data Flow

1. User message arrives at the FastAPI control plane on `ai-master`.
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY).
3. The appropriate LLM backend processes the prompt and may invoke tools.
4. Tools execute

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:43 PM EST.*
