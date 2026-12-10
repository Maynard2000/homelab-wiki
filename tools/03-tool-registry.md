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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) fire before the LLM fallback.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` at `ROUTER_URL/chat/completions` with a 2.5 s timeout and `max_tokens: 6`. The response is parsed for the first occurrence of CHAT, CODE, or STRATEGY.
4. **Default** — If the LLM call fails or returns nothing, the tool falls back to STRATEGY if strategy keywords are present, otherwise CODE.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | Purpose | Args |
|------|---------|------|
| `audit_node` | Read-only OS/disk audit on a target node | `hostname` |
| `check_docker` | Docker status + running containers on all nodes | — |
| `cluster_health` | Role-aware health check across all nodes | — |
| `cluster_temps` | CPU/GPU temperatures across all nodes | — |
| `cluster_uptime` | Uptime + 1-min load average across all nodes | — |
| `discover_nodes` | LAN scan, update online/offline in inventory | — |
| `du_disk_usage` | Sorted disk usage per directory on each node | `path`, `top`, `min_mb`, `hostname` |
| `hardware_inventory` | Motherboard, RAM, GPU, NIC, SSD specs | `node`, `refresh` |
| `inspect_docker` | Read-only Docker inspection on a target node | `hostname`, `container`, `tail` |
| `read_inventory` | List all cluster machines from inventory.json | — |
| `restart_service` | Restart allowlisted service (e.g. `raphael-web`) | `service`, `confirmed` |
| `update_topology_cfg` | Edit node services, mounts, alert thresholds | `node`, `role_badge`, `purpose`, … |

### Code Surgery & Repository Tools

| Tool | Purpose | Args |
|------|---------|------|
| `code_audit_indexer` | Graph-augmented RAG index of a source file | `path`, `query`, `os`, `arch`, … |
| `create_tool` | Draft a new tool and stage for approval | `tool_name`, `spec` |
| `git_sync` | Stage, commit, tag, push in raphael/homelab-iac | `repo`, `message` |
| `grep_repo` | Regex search across repos, token-efficient | `repo`, `pattern`, `glob`, `context` |
| `read_file` | Read a local text/YAML/Python file | `path` |
| `repo_map` | Full file list, AST functions, YAML keys | `repo` |
| `scout_and_surgery` | AST map → scout → draft multi-file patch | `repo`, `task` |
| `reset_sandbox` | Immutable overlayroot reset on sandbox node | `**kwargs` |
| `stage_netboot` | Stage netboot configuration | `**kwargs` |

### Knowledge, Memory & Web

| Tool | Purpose | Args |
|------|---------|------|
| `rag_search` | Semantic vector search (Qdrant on orin-nano) | `query` |
| `sync_rag` | Rebuild/update Qdrant RAG index from Git | `reset` |
| `remember_fact` | Stage behavioral inference for approval | `fact`, `confidence`, `evidence` |
| `save_skill` | Append validated runbook to SKILLS.md | `title`, `steps` |
| `search_history` | Search past chat threads | `query`, `limit` |
| `fetch_url` | Extract readable text from a URL | `url` |
| `web_search` | Public web search for docs/releases | `query` |
| `vision_analyze` | Image analysis via Qwen2.5-VL-7B on agx-orin | `image_path`, `question` |

### Wiki (OtterWiki / wiki.home)

| Tool | Purpose | Args |
|------|---------|------|
| `wiki_read` | List or read a Markdown page | `page` |
| `wiki_write` | Create/update a page and commit to Git | `page`, `content` |
| `wiki_search` | Keyword search across all `.md` pages | `keyword` |
| `wiki_manage` | Move, delete, or trigger RAG re-index | `action`, `src`, `dst` |
| `curate_wiki` | Wiki curation operations | `**kwargs` |

### Other

| Tool | Purpose | Args |
|------|---------|------|
| `scan_source_directories` | Scan source directories | `**kwargs` |

---

## Deployment & Wiring

- **Playbook**: `ai-master.yml` provisions the control plane on `ai-master`. It installs the Python venv, deploys `~/lab-runner/`, and registers `raphael.service` as a user-level systemd unit under `ctrl_user`.
- **TTS subsystem**: `deploy_raphael_tts_ubuntu.yml` installs Piper TTS with `onnxruntime-gpu` in a dedicated venv under `{{ piper_dir }}`, creating directories for models, references, output, and voices.
- **Voice migration**: `migrate-raphael-voice.yml` copies ONNX voice config (`raphael.onnx.json`) from a source config into the export directory.
- **Mutating tools** (`reset_sandbox`, `create_tool`, `restart_service`, `remember_fact`, `save_skill`) are gated behind a confirmation step — Raphael must ask the operator before execution.
- **Background watchdog**: A 180-second hang-watchdog is wired into task heartbeats and the ticket engine to detect and recover stalled tool invocations.
- **Inventory naming**: `worker-01` (formerly `pi4-worker-01`) is the canonical hostname used across telemetry

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:19 AM EST.*
