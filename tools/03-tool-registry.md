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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force a tier.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout. The model returns exactly one word: CHAT, CODE, or STRATEGY.
4. **Default** — On timeout or failure, falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Complete Tool Table

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `audit_node.py` | `audit_node` | Read-only baseline and disk audit on a target node |
| `check_docker.py` | `check_docker` | Docker service status and running containers across cluster |
| `cluster_health.py` | `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps.py` | `cluster_temps` | CPU and GPU temperatures across all nodes |
| `cluster_uptime.py` | `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `create_tool.py` | `create_tool` | Draft a new read-only homelab tool for approval |
| `curate_wiki.py` | `curate_wiki` | Wiki curation operations |
| `discover_nodes.py` | `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage.py` | `du_disk_usage` | Sorted disk usage per directory on each node |
| `fetch_url.py` | `fetch_url` | Fetch readable plain text from an HTTP/HTTPS URL |
| `git_sync.py` | `git_sync` | Stage, commit, tag, and push in raphael or homelab-iac |
| `grep_repo.py` | `grep_repo` | Regex search across repos with context lines |
| `hardware_inventory.py` | `hardware_inventory` | Read or re-probe hardware specs (CPU, RAM, GPU, NICs) |
| `rag_search.py` | `rag_search` | Semantic vector search across playbooks/docs/wiki in Qdrant |
| `read_file.py` | `read_file` | Read a local text/Markdown/YAML/Python file |
| `read_inventory.py` | `read_inventory` | List all cluster machines with IPs, OS, hardware |
| `remember_fact.py` | `remember_fact` | Stage a learned inference into profile_user.yaml |
| `repo_map.py` | `repo_map` | Inspect file list, AST functions, routes, config keys |
| `restart_service.py` | `restart_service` | Restart allowlisted service (raphael-web) after patches |
| `save_skill.py` | `save_skill` | Append a validated runbook to SKILLS.md |
| `scout_and_surgery.py` | `scout_and_surgery` | Map repo, scout targets, draft multi-file patches |
| `search_history.py` | `search_history` | Search past chat threads for decisions/topics |
| `stage_netboot.py` | `stage_netboot` | Stage netboot operations |
| `sync_rag.py` | `sync_rag` | Rebuild or incrementally update Qdrant RAG index |
| `update_topology_cfg.py` | `update_topology_cfg` | Track node services, mounts, alert thresholds |
| `vision_analyze.py` | `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |
| `web_search.py` | `web_search` | Search the public web for docs/releases |
| `wiki_manage.py` | `wiki_manage` | Move/rename/delete wiki pages or trigger re-index |
| `wiki_read.py` | `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_search.py` | `wiki_search` | Keyword search across all .md wiki pages |
| `wiki_write.py` | `wiki_write` | Create or update a wiki page and commit to Git |

---

## Deployment & Wiring

### Control Plane (`ai-master.yml`)

The `ai-master.yml` Ansible playbook deploys the Raphael control plane as a user-level systemd unit:

- **Working directory:** `{{ runner_dir }}`
- **Runtime:** `uvicorn web:app` bound to `127.0.0.1:{{ raphael_port }}`
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **User scope:** Runs as `ctrl_user` with `XDG_RUNTIME_DIR=/run/user/1000`
- **Boot target:** `default.target` (user session)
- **Retired services:** Hermes and SkillClaw are explicitly `enabled: false` / `state: stopped`

### TTS / Voice Pipeline (`deploy_raphael_tts_ubuntu.yml`)

A separate playbook provisions text-to-speech on Ubuntu nodes:

- **System packages:** `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Directory structure:** `{{ raphael_dir }}` with subdirectories for `models`, `refs`, `output`, `scripts`, plus `{{ piper_dir }}` with `voices`
- **Python venv:** `{{ piper_dir }}/venv` with `numpy` and `onnxruntime-gpu`
- **Voice model migration:** `migrate-raphael-voice.yml` copies `raphael.onnx.json` config to the export directory

### Data Flow Summary

1. User prompt hits `web:app` (FastAPI on `ai-master`)
2. `router_triage.py` classifies tier → selects backend model
3. Model decides which tool(s) to call from the registry
4. Tool executes via SSH to target nodes or local APIs (Qdrant, web search)
5. Results stream back through the control plane to the user

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:58 PM EST.*
