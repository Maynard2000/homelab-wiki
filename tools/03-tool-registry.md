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
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5 s timeout. The model returns a single word: CHAT, CODE, or STRATEGY.
4. **Default** — Falls back to CODE if the LLM call fails.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | What It Does |
|------|-------------|
| `audit_node` | Read-only baseline + disk audit on a target node |
| `check_docker` | Docker service status and running containers on all nodes |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures across all nodes |
| `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `discover_nodes` | LAN scan to discover SSH-accessible nodes, refreshes inventory |
| `du_disk_usage` | Sorted disk usage per directory on each node |
| `hardware_inventory` | Read or re-probe hardware specs (RAM, GPU, NICs, SSD) |
| `read_inventory` | List all known cluster machines from `inventory.json` |

### Code & Repository Operations

| Tool | What It Does |
|------|-------------|
| `create_tool` | Draft a new read-only tool and stage for approval |
| `git_sync` | Stage, commit, tag, and push changes (refuses deletions) |
| `grep_repo` | Regex search across `homelab-iac` or `lab-runner` |
| `read_file` | Read a local text/Markdown/YAML/Python file |
| `repo_map` | Inspect file list, AST functions, routes, config keys |
| `restart_service` | Restart allowlisted service (`raphael-web`) after patches |
| `scout_and_surgery` | Map repo → scout targets → draft multi-file patches → stage diff |

### Knowledge & Memory

| Tool | What It Does |
|------|-------------|
| `rag_search` | Semantic vector search across playbooks/docs via Qdrant on `orin-nano` |
| `remember_fact` | Stage a behavioral inference into `profile_user.yaml` for approval |
| `save_skill` | Append a validated runbook to `SKILLS.md` |
| `search_history` | Search past chat threads for prior decisions or topics |
| `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |

### Wiki (OtterWiki / wiki.home)

| Tool | What It Does |
|------|-------------|
| `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_search` | Keyword search across all `.md` pages on sandbox |
| `wiki_write` | Create or update a Markdown page and commit to Git |
| `wiki_manage` | Move/rename/delete pages or trigger RAG re-index |
| `curate_wiki` | Wiki curation operations |

### Web & Vision

| Tool | What It Does |
|------|-------------|
| `fetch_url` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |
| `vision_analyze` | Analyze images/screenshots via Qwen2.5-VL-7B on `agx-orin` |

### Topology & Provisioning

| Tool | What It Does |
|------|-------------|
| `update_topology_cfg` | Add/remove node services, mounts, alert thresholds |
| `stage_netboot` | Stage netboot provisioning actions |

---

## Deployment & Wiring

### Control Plane (`ai-master.yml`)

The `ai-master.yml` Ansible playbook deploys the Raphael control plane:

- **Systemd unit**: User-level `raphael.service` under `ctrl_user`, `WantedBy=default.target`
- **Runtime**: `uvicorn web:app` bound to `127.0.0.1` on `raphael_port`
- **Restart policy**: `Restart=always`, `RestartSec=3`
- **Retired services**: Hermes and SkillClaw are explicitly disabled/stopped

### TTS Pipeline (`deploy_raphael_tts_ubuntu.yml`)

A separate playbook provisions text-to-speech on Ubuntu nodes:

- **Dependencies**: `yt-dlp`, `espeak-ng`, `python3-venv`, `python3-pip`, `curl`
- **Directory structure**: `models/`, `refs/`, `output/`, `scripts/` under `raphael_dir`; `voices/` under `piper_dir`
- **Python venv**: Installs `numpy` and `onnxruntime-gpu` in `piper_dir/venv`
- **Voice model**: Exported as `raphael.onnx.json` via `migrate-raphael-voice.yml`

### Data Flow

1. User prompt hits the FastAPI app on `ai-master`
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY)
3. The appropriate LLM backend processes the prompt and may invoke tools
4. Tools execute via SSH to cluster nodes or local Python calls
5. Results flow back through the control plane to the user

### Recent Changes

- **4-zone KV cache architecture** added to the orchestrator with thread lifecycle and context-aware `create_tool` gate
- **Tool parse/lint errors** capped at 2 consecutive retries in the harness
- **Wiki guard** enforces max 4-column mobile table linter and centralized path/markdown linting with error recovery

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:14 AM EST.*
