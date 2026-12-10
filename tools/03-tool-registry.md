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
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5 s timeout. The model returns a single word.
4. **Default** — Falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures across cluster |
| `cluster_uptime` | Uptime and 1-min load average across nodes |
| `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage` | Sorted directory disk usage per node |
| `hardware_inventory` | Read or re-probe hardware specs (RAM, GPU, NICs, SSD) |
| `inspect_docker` | Read-only Docker inspection on a specific node |
| `read_inventory` | List all known cluster machines from inventory.json |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | AST-index a source file with symbol/import graph for patching |
| `create_tool` | Draft a new tool and stage it for approval |
| `git_sync` | Stage, commit, tag, and push in raphael or homelab-iac |
| `grep_repo` | Regex search across repos returning matching lines |
| `read_file` | Read a local text/YAML/Python file |
| `repo_map` | Inspect file list, AST functions, routes, config keys |
| `scout_and_surgery` | Multi-file patch workflow (map → scout → draft → diff) |
| `restart_service` | Restart allowlisted service after patches |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Semantic vector search across playbooks/docs/wiki in Qdrant |
| `remember_fact` | Stage a learned inference into profile_user.yaml |
| `save_skill` | Append a validated runbook to SKILLS.md |
| `search_history` | Search past chat threads for prior decisions |
| `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_search` | Keyword search across all .md pages |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_manage` | Move/rename/delete pages or trigger re-index |
| `curate_wiki` | Wiki curation operations |

### Web & Vision

| Tool | Purpose |
|------|---------|
| `fetch_url` | Fetch readable plain text from an HTTP/HTTPS URL |
| `web_search` | Public web search for docs/releases/troubleshooting |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |

### Specialised / Mutating

| Tool | Purpose |
|------|---------|
| `reset_sandbox` | Immutable overlayroot reset (mutating — confirmation-gated) |
| `stage_netboot` | Stage netboot configuration |
| `scan_source_directories` | Scan source directories across cluster |
| `update_topology_cfg` | Edit node services, mounts, alert thresholds on topology |

---

## Deployment & Wiring

The entire stack is provisioned by the `ai-master.yml` Ansible playbook:

- **Service unit**: `raphael.service` (user-scoped systemd) runs uvicorn on `127.0.0.1:{{ raphael_port }}`.
- **Working directory**: `{{ runner_dir }}` (typically `~/lab-runner`).
- **Virtual environment**: `{{ runner_dir }}/.venv` — all tool dependencies live here.
- **TTS subsystem**: A separate `deploy_raphael_tts_ubuntu.yml` playbook installs Piper TTS with `onnxruntime-gpu`, creates directories for models/refs/output, and deploys voice configs via `migrate-raphael-voice.yml`.
- **Retired services**: Hermes and SkillClaw are explicitly disabled/stopped to prevent port conflicts.
- **Watchdog**: A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine (commit `5bd72a6`).
- **Mutating tool gate**: `reset_sandbox` requires explicit confirmation before execution (commit `e79e263`), passing `homelab-iac` inventory.ini and verifying boot timestamp change post-reset.

All tools are invoked synchronously by the FastAPI app's tool-dispatch layer. The `router_triage.py` module gates which LLM backend handles the request, and the selected model decides which tools to call based on the conversation context.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:11 AM EST.*
