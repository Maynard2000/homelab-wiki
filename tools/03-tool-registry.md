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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force-tier the prompt.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5 s timeout and `max_tokens: 6`.
4. **Default** — Falls back to CODE if the LLM is unreachable.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures (°C) across cluster |
| `cluster_uptime` | Uptime and 1-min load average across nodes |
| `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage` | Sorted disk usage per directory on each node |
| `hardware_inventory` | Read or re-probe hardware specs (CPU, RAM, GPU, NICs) |
| `read_inventory` | List all known cluster machines from `inventory.json` |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `create_tool` | Draft a new read-only tool and stage for approval |
| `git_sync` | Stage, commit, tag, and push changes (refuses deletions) |
| `grep_repo` | Regex search across `homelab-iac` or `lab-runner` |
| `read_file` | Read a local text/YAML/Python file |
| `repo_map` | Inspect file list, AST functions, routes, config keys |
| `restart_service` | Restart allowlisted service (`raphael-web`) |
| `scout_and_surgery` | Map → scout → draft multi-file patches → stage diff |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Semantic vector search across playbooks/docs (Qdrant) |
| `remember_fact` | Stage a behavioral inference for operator approval |
| `save_skill` | Append a validated runbook to `SKILLS.md` |
| `search_history` | Search past chat threads for prior decisions |
| `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |

### Wiki (OtterWiki / wiki.home)

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages |
| `wiki_search` | Keyword search across all `.md` pages |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_manage` | Move, delete, or trigger RAG re-index |
| `curate_wiki` | Wiki curation operations |

### Web & Vision

| Tool | Purpose |
|------|---------|
| `fetch_url` | Fetch readable plain text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs/releases |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |

### Topology & Provisioning

| Tool | Purpose |
|------|---------|
| `update_topology_cfg` | Track node services, mounts, alert thresholds |
| `stage_netboot` | Stage network boot configuration |

---

## Deployment & Wiring

### Control Plane (`ai-master.yml`)

The `ai-master.yml` playbook deploys the Raphael control plane as a **user-level systemd unit**:

- **Working directory:** `{{ runner_dir }}`
- **Runtime:** `uvicorn web:app` bound to `127.0.0.1:{{ raphael_port }}`
- **User:** `ctrl_user` (UID 1000, `XDG_RUNTIME_DIR=/run/user/1000`)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **Boot target:** `default.target`
- **Retired services:** Hermes and SkillClaw are explicitly `enabled: false` / `state: stopped`

### TTS / Voice Pipeline (`deploy_raphael_tts_ubuntu.yml`)

A separate playbook provisions text-to-speech on Ubuntu nodes:

- **System packages:** `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Directory structure:** `models/`, `refs/`, `output/`, `scripts/` under `{{ raphael_dir }}`; `voices/` under `{{ piper_dir }}`
- **Python venv:** `{{ piper_dir }}/venv` with `numpy` and `onnxruntime-gpu`
- **Voice model export:** `migrate-raphael-voice.yml` copies `raphael.onnx.json` config to the export directory

### Data Flow Summary

1. User message arrives at the FastAPI endpoint on `ai-master`
2. `router_triage.py` classifies the prompt → CHAT / CODE / STRATEGY
3. The tier determines which LLM backend handles the request (3B local, 14B on z170n, or 32B on agx-orin)
4. The LLM may invoke any tool from the registry via function calling
5. Tool results flow back through the control plane to the user
6. `sync_rag` keeps the Qdrant vector store on `orin-nano` current with canonical Git sources

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:20 AM EST.*
