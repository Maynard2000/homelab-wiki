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
3. **LLM fallback** — If no rule matches, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL` with a 2.5 s timeout and `max_tokens: 6`. The model returns a single tier word.
4. **Final default** — On timeout or parse failure, falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Complete Tool Table

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `audit_node.py` | `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker.py` | `check_docker` | Docker service status and running containers on all nodes |
| `cluster_health.py` | `cluster_health` | Role-aware health check across all cluster nodes |
| `cluster_temps.py` | `cluster_temps` | CPU/GPU temperatures across all nodes |
| `cluster_uptime.py` | `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `code_audit_indexer.py` | `code_audit_indexer` | Audit a source file, build symbol/import graph, return ranked snippets |
| `create_tool.py` | `create_tool` | Draft a new read-only tool and stage for approval |
| `curate_wiki.py` | `curate_wiki` | Wiki curation operations |
| `discover_nodes.py` | `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage.py` | `du_disk_usage` | Sorted disk usage per directory on each node |
| `fetch_url.py` | `fetch_url` | Fetch and extract readable text from a URL |
| `git_sync.py` | `git_sync` | Stage, commit, tag, and push in raphael or homelab-iac repos |
| `grep_repo.py` | `grep_repo` | Regex search across repos with context lines |
| `hardware_inventory.py` | `hardware_inventory` | Read or re-probe hardware specs (CPU, RAM, GPU, NICs, disks) |
| `rag_search.py` | `rag_search` | Semantic vector search across playbooks/docs/wiki via Qdrant |
| `read_file.py` | `read_file` | Read a local text/Markdown/YAML/Python file |
| `read_inventory.py` | `read_inventory` | List all cluster machines from inventory.json |
| `remember_fact.py` | `remember_fact` | Stage a learned inference into profile_user.yaml |
| `repo_map.py` | `repo_map` | Inspect file list, AST functions, routes, config keys |
| `restart_service.py` | `restart_service` | Restart allowlisted service after patches |
| `save_skill.py` | `save_skill` | Append a validated runbook to SKILLS.md |
| `scan_source_directories.py` | `scan_source_directories` | Scan source directories across the cluster |
| `scout_and_surgery.py` | `scout_and_surgery` | Map repo, scout targets, draft multi-file patches |
| `search_history.py` | `search_history` | Search past chat threads for decisions/commands |
| `stage_netboot.py` | `stage_netboot` | Stage netboot operations |
| `sync_rag.py` | `sync_rag` | Rebuild or incrementally update Qdrant RAG index |
| `update_topology_cfg.py` | `update_topology_cfg` | Track services, mounts, alert thresholds on topology |
| `vision_analyze.py` | `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |
| `web_search.py` | `web_search` | Public web search for docs/releases/troubleshooting |
| `wiki_manage.py` | `wiki_manage` | Move/rename/delete wiki pages or trigger re-index |
| `wiki_read.py` | `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_search.py` | `wiki_search` | Keyword search across all wiki .md pages |
| `wiki_write.py` | `wiki_write` | Create/update a wiki page and commit to Git |

---

## Deployment & Wiring

### Control Plane (`ai-master.yml`)

The `ai-master.yml` Ansible playbook deploys the Raphael control plane to `ai-master`:

- **Systemd unit**: User-level `raphael.service` under `ctrl_user`, `WantedBy=default.target`
- **Runtime**: `XDG_RUNTIME_DIR=/run/user/1000`, uvicorn bound to `127.0.0.1` on `{{ raphael_port }}`
- **Retired services**: Hermes and SkillClaw are explicitly `enabled: false` / `state: stopped`

### TTS / Voice Pipeline (`deploy_raphael_tts_ubuntu.yml`)

A separate playbook provisions text-to-speech on Ubuntu nodes:

- **System packages**: `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Directory structure**: `{{ raphael_dir }}/models`, `refs`, `output`, `scripts` plus `{{ piper_dir }}/voices`
- **Python venv**: `{{ piper_dir }}/venv` with `numpy` and `onnxruntime-gpu`
- **Voice model export**: `migrate-raphael-voice.yml` copies `raphael.onnx.json` config to the export directory

### Data Flow

1. User prompt arrives at the FastAPI endpoint on `ai-master`
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY)
3. The tier determines which LLM backend handles the request
4. The LLM may invoke any tool from the registry via `run()` calls
5. Tool results flow back through the LLM to the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:58 PM EST.*
