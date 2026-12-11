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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the tier without an LLM call.
3. **Short-prompt heuristic** — Prompts ≤ 4 words with no known target (hostname, file extension) default to CHAT.
4. **LLM fallback** — A 2.5-second call to `qwen2.5-3b-instruct` at `ROUTER_URL` classifies the prompt; if the call fails, the system defaults to CODE (or STRATEGY if strategy keywords are present).

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline + disk audit on a target node |
| `check_docker` | Docker service status and running containers across all nodes |
| `cluster_health` | Role-aware health check across all inventory nodes |
| `cluster_temps` | CPU/GPU temperatures in °C across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage` | Sorted directory disk usage per node |
| `hardware_inventory` | Read or re-probe hardware specs (CPU, RAM, GPU, NICs) |
| `inspect_docker` | Read-only Docker inspection on a specific node |
| `read_inventory` | List all known cluster machines from `inventory.json` |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | AST-index a source file with symbol/import graph for patching |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `read_file` | Read a local text/YAML/Python file |
| `repo_map` | Inspect file list, AST functions, routes, config keys |
| `scout_and_surgery` | Multi-file patch workflow: map → scout → draft → diff |
| `git_sync` | Stage, commit, tag, and push in raphael or homelab-iac |
| `create_tool` | Draft a new tool and stage it for approval |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Semantic vector search across playbooks/docs in Qdrant |
| `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |
| `search_history` | Search past chat threads for prior decisions |
| `remember_fact` | Stage a learned inference into `profile_user.yaml` |
| `save_skill` | Append a validated runbook to `SKILLS.md` |

### Wiki (OtterWiki / wiki.home)

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_search` | Keyword search across all `.md` pages |
| `wiki_manage` | Move, rename, delete pages or trigger re-index |
| `curate_wiki` | Curate wiki content |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search` | Search the public web for docs/releases |
| `fetch_url` | Fetch readable plain text from an HTTP(S) URL |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |

### Output & Spooling

| Tool | Purpose |
|------|---------|
| `read_output` | Read a line range from a spooled log in `/tmp/raphael_out/` |
| `search_output` | Search a spooled log for a symbol/error/keyword |

### Mutation & Safety

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart allowlisted service after confirmation |
| `reset_sandbox` | Reset sandbox environment (confirmation-gated) |
| `stage_netboot` | Stage netboot configuration |
| `update_topology_cfg` | Edit node roles, services, mounts, alert thresholds |

---

## Shared Execution Harness (`_exec.py`)

All tools that run remote commands share a common execution harness in `tools/_exec.py`. This module provides:

- **Spooling** — Command output is written to `/tmp/raphael_out/` with shortened filenames, enabling `read_output` and `search_output` to retrieve results without flooding the LLM context.
- **Redaction** — Sensitive values (tokens, passwords) are stripped from spooled output before it reaches the model.
- **Output search** — `search_output` supports multi-token fallback for compound patterns, allowing Raphael to grep within spooled logs for specific errors or symbols.
- **Retry on validation errors** — The harness nudges the model to retry when tool argument validation fails, reducing dead-end responses.

---

## Deployment & Wiring

The entire stack is deployed via the `ai-master.yml` Ansible playbook:

1. **Virtual environment** — A Python venv is created at `{{ runner_dir }}/.venv` with all tool dependencies.
2. **Systemd unit** — `raphael.service` is installed as a user-level unit under `ctrl_user`, launching uvicorn on `127.0.0.1:{{ raphael_port }}`.
3. **Restart policy** — `Restart=always` with a 3-second delay ensures the control plane recovers from crashes.
4. **Retired services** — Hermes and SkillClaw are explicitly disabled and stopped to prevent port conflicts or zombie processes.
5. **TTS companion** — A separate `deploy_raphael_tts_ubuntu.yml` playbook provisions Piper TTS with `onnxruntime-gpu`, voice models, and output directories under `{{ raphael_dir }}`.

The data flow is: **User prompt → `router_triage.py` tier classification → tier-appropriate LLM → tool invocation via `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:00 PM EST.*
