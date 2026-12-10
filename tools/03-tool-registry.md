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
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5 s timeout. The model returns exactly one word: CHAT, CODE, or STRATEGY.
4. **Default** — Falls back to STRATEGY if strategy keywords are found; otherwise CODE.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | Purpose | Key Args |
|------|---------|----------|
| `audit_node` | Read-only baseline & disk audit on a node | `hostname` |
| `check_docker` | Docker status + running containers on all nodes | — |
| `cluster_health` | Role-aware health check across all nodes | — |
| `cluster_temps` | CPU/GPU temperatures across all nodes | — |
| `cluster_uptime` | Uptime & 1-min load average across all nodes | — |
| `discover_nodes` | LAN scan, update online/offline status in inventory | — |
| `du_disk_usage` | Sorted disk usage per directory on each node | `path`, `top`, `hostname` |
| `hardware_inventory` | Read or re-probe hardware specs (RAM, GPU, NICs) | `node`, `refresh` |
| `inspect_docker` | Read-only Docker inspection on a target node | `hostname`, `container` |
| `read_inventory` | List all cluster machines from inventory.json | — |

### Code & Repository Operations

| Tool | Purpose | Key Args |
|------|---------|----------|
| `code_audit_indexer` | AST-index a source file, return ranked snippets | `path`, `query` |
| `create_tool` | Draft a new tool and stage for approval | `tool_name`, `spec` |
| `git_sync` | Stage, commit, tag, and push to Git | `repo`, `message` |
| `grep_repo` | Regex search across repos with context | `repo`, `pattern`, `glob` |
| `read_file` | Read a local text/YAML/Python file | `path` |
| `repo_map` | Inspect file list, AST functions, config keys | `repo` |
| `scout_and_surgery` | Map repo, scout targets, draft multi-file patches | `repo`, `task` |
| `scan_source_directories` | Scan source directories for analysis | — |

### Knowledge & Memory

| Tool | Purpose | Key Args |
|------|---------|----------|
| `rag_search` | Semantic vector search across playbooks & wiki | `query` |
| `remember_fact` | Stage a learned inference for operator approval | `fact`, `confidence` |
| `save_skill` | Append a validated runbook to SKILLS.md | `title`, `steps` |
| `search_history` | Search past chat threads for prior decisions | `query`, `limit` |
| `sync_rag` | Rebuild or incrementally update Qdrant RAG index | `reset` |

### Wiki (OtterWiki / wiki.home)

| Tool | Purpose | Key Args |
|------|---------|----------|
| `wiki_read` | List or read a Markdown page | `page` |
| `wiki_search` | Keyword search across all .md pages | `keyword` |
| `wiki_write` | Create/update a page and commit to Git | `page`, `content` |
| `wiki_manage` | Move, delete, or trigger RAG re-index | `action`, `src`, `dst` |
| `curate_wiki` | Curate wiki content | — |

### Web, Vision & Networking

| Tool | Purpose | Key Args |
|------|---------|----------|
| `fetch_url` | Extract readable text from an HTTP/HTTPS URL | `url` |
| `web_search` | Public web search for docs/releases | `query` |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin | `image_path`, `question` |
| `stage_netboot` | Stage network boot configuration | — |

### Mutating & Service Control

| Tool | Purpose | Key Args |
|------|---------|----------|
| `restart_service` | Restart allowlisted service after patches | `service`, `confirmed` |
| `reset_sandbox` | Immutable overlayroot reset (confirmation-gated) | — |
| `update_topology_cfg` | Edit node services, mounts, alert thresholds | `node`, `metric`, `warn`, `crit` |

---

## Deployment & Wiring

The entire stack is deployed via the `ai-master.yml` Ansible playbook:

- **Service unit**: `raphael.service` (user-scoped systemd) runs uvicorn on `127.0.0.1:{{ raphael_port }}`.
- **Working directory**: `{{ runner_dir }}` (the lab-runner checkout).
- **Virtual environment**: `{{ runner_dir }}/.venv` — all tool dependencies live here.
- **Restart policy**: `Restart=always`, `RestartSec=3`, enabled at boot.
- **Retired services**: Hermes and SkillClaw are explicitly stopped and disabled.

A companion playbook `deploy_raphael_tts_ubuntu.yml` provisions the TTS subsystem (Piper voices, espeak-ng, yt-dlp) with its own directory tree and Python venv under `{{ piper_dir }}`.

The `migrate-raphael-voice.yml` playbook handles voice model migration, exporting ONNX configs to the export directory.

All tools are invoked in-process by the FastAPI app — no separate daemons. The tier router selects which LLM backend handles the request, and the chosen model's function-call output triggers the corresponding tool's `run()` method directly within the uvicorn worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:32 AM EST.*
