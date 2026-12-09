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
3. **Short-prompt heuristic** — ≤ 4 words with no known target → CHAT.
4. **LLM fallback** — Calls `qwen2.5-3b-instruct` at `ROUTER_URL` with a 2.5 s timeout; parses the single-word response.
5. **Default** — Falls back to STRATEGY if strategy keywords match, otherwise CODE.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only OS/package/disk baseline on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast role-aware health check across inventory |
| `cluster_temps` | CPU/GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime + 1-min load average across all nodes |
| `discover_nodes` | LAN scan to update online/offline status in inventory |
| `du_disk_usage` | Sorted disk usage per directory on each node |
| `hardware_inventory` | Saved or live-probed hardware specs (CPU, RAM, GPU, NICs) |
| `read_inventory` | List all cluster machines, IPs, OS, hardware from inventory.json |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `create_tool` | Draft a new read-only tool staged for approval |
| `git_sync` | Stage, commit, tag, and push changes (refuses deletions) |
| `grep_repo` | Regex search across homelab-iac or lab-runner |
| `read_file` | Read a local text/YAML/Python file |
| `repo_map` | Full file list, AST functions, routes, config keys |
| `scout_and_surgery` | Multi-file patch workflow (map → scout → draft → diff) |
| `restart_service` | Restart allowlisted service (`raphael-web`) after patches |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Semantic vector search across playbooks/docs in Qdrant |
| `remember_fact` | Stage a behavioral inference into profile_user.yaml |
| `save_skill` | Append a validated runbook to SKILLS.md |
| `search_history` | Search past chat threads for prior decisions |
| `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |

### Wiki (OtterWiki / wiki.home)

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read a specific Markdown page |
| `wiki_search` | Keyword search across all .md pages |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_manage` | Move, rename, delete pages, or trigger re-index |
| `curate_wiki` | Wiki curation operations |

### Web & Vision

| Tool | Purpose |
|------|---------|
| `fetch_url` | Extract readable plain text from an HTTP(S) URL |
| `web_search` | Public web search for docs/releases/troubleshooting |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |

### Topology & Provisioning

| Tool | Purpose |
|------|---------|
| `update_topology_cfg` | Track node services, mounts, alert thresholds |
| `stage_netboot` | Stage netboot provisioning actions |

---

## Deployment & Wiring

### Control Plane (`ai-master.yml`)

The `ai-master.yml` Ansible playbook deploys the Raphael control plane:

- **Systemd unit**: User-level `raphael.service` under `ctrl_user`, `WantedBy=default.target`
- **Runtime**: `XDG_RUNTIME_DIR=/run/user/1000`
- **Handler**: Notifies "Reload user systemd and restart raphael" on change
- **Retired services**: Hermes and SkillClaw are explicitly `enabled: false` / `state: stopped`

### TTS / Voice Pipeline (`deploy_raphael_tts_ubuntu.yml`)

A separate playbook provisions text-to-speech on Ubuntu nodes:

- **System packages**: `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Directory structure**: `models/`, `refs/`, `output/`, `scripts/` under `{{ raphael_dir }}`; `voices/` under `{{ piper_dir }}`
- **Python venv**: Installs `numpy` and `onnxruntime-gpu` into `{{ piper_dir }}/venv`
- **Voice model export**: `migrate-raphael-voice.yml` copies `raphael.onnx.json` config to the export directory

### Data Flow Summary

1. User message arrives at the FastAPI endpoint (`web:app` on `127.0.0.1:{{ raphael_port }}`)
2. `router_triage.py` classifies the prompt → CHAT / CODE / STRATEGY
3. The appropriate backend model (3B / 14B / 32B) processes the prompt
4. If a tool call is needed, the model emits a JSON tool invocation
5. The harness parses the tool call, enforces a **2-retry cap** on consecutive parse/lint errors, and dispatches to the matching `run()` function
6. Tool results are returned to the model for final response generation

### Recent Architectural Additions

- **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate (commit `350d283`)
- **Harness error cap**: consecutive tool parse/lint errors are capped at 2 retries before aborting (commit `44e802c`)
- **Wiki guard linter**: enforces max 4-column

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:27 PM EST.*
