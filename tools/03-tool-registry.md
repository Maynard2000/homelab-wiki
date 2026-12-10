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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force their tier.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5 s timeout. The model returns a single word.
4. **Default** — Falls back to STRATEGY if strategy keywords appear; otherwise CODE.

---

## Complete Tool Table

### Infrastructure & Cluster Monitoring

| Tool | Function | Description |
|------|----------|-------------|
| `audit_node` | `run(hostname)` | Read-only baseline/disk audit on a target node |
| `check_docker` | `run()` | Docker service status + running containers on all nodes |
| `cluster_health` | `run()` | Fast role-aware health check across all nodes |
| `cluster_temps` | `run()` | CPU/GPU temperatures across all nodes |
| `cluster_uptime` | `run()` | Uptime and 1-min load average across all nodes |
| `discover_nodes` | `run()` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage` | `run()` | Sorted disk usage per directory on each node |
| `hardware_inventory` | `run(node, refresh)` | Read or re-probe hardware specs (CPU, RAM, GPU, NICs) |
| `inspect_docker` | `run()` | Read-only Docker inspection on a target node |
| `read_inventory` | `run()` | List all cluster machines, IPs, OS, hardware from inventory.json |

### Code & Repository Operations

| Tool | Function | Description |
|------|----------|-------------|
| `code_audit_indexer` | `run(**kwargs)` | Graph-augmented RAG index of a source file for patching |
| `create_tool` | `run(tool_name, spec)` | Draft a new homelab tool and stage for approval |
| `git_sync` | `run(repo, message)` | Stage, commit, tag, and push in raphael or homelab-iac |
| `grep_repo` | `run(repo, pattern, glob, context)` | Regex search across repos with context lines |
| `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file |
| `repo_map` | `run(repo)` | Inspect file list, AST functions, routes, config keys |
| `scout_and_surgery` | `run(repo, task)` | Map → scout → draft verified multi-file patches |
| `scan_source_directories` | `run(**kwargs)` | Scan source directories on cluster nodes |

### Knowledge & Memory

| Tool | Function | Description |
|------|----------|-------------|
| `rag_search` | `run(query)` | Semantic vector search across playbooks/docs/wiki in Qdrant |
| `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned inference for operator approval |
| `search_history` | `run(query, limit)` | Search past chat threads for prior decisions/topics |
| `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index |

### Wiki (OtterWiki / wiki.home)

| Tool | Function | Description |
|------|----------|-------------|
| `curate_wiki` | `run(**kwargs)` | Curate wiki content |
| `wiki_manage` | `run(action, src, dst)` | Move/rename/delete wiki pages or trigger re-index |
| `wiki_read` | `run(page)` | List or read Markdown pages on wiki.home |
| `wiki_search` | `run(keyword)` | Keyword search across all .md pages |
| `wiki_write` | `run(page, content)` | Create/update a wiki page and commit to Git |

### Web, Vision & Utilities

| Tool | Function | Description |
|------|----------|-------------|
| `fetch_url` | `run(url)` | Fetch readable plain text from an HTTP/HTTPS URL |
| `vision_analyze` | `run(image_path, question)` | Analyze images via Qwen2.5-VL-7B on agx-orin |
| `web_search` | `run(query)` | Public web search for docs/releases/troubleshooting |
| `restart_service` | `run(service, confirmed)` | Restart allowlisted service after patches |
| `save_skill` | `run(title, steps)` | Append a validated runbook to SKILLS.md |
| `update_topology_cfg` | `run(node, ...)` | Track services, mounts, alert thresholds on topology |
| `reset_sandbox` | `run(**kwargs)` | Immutable overlayroot reset via homelab-iac inventory |
| `stage_netboot` | `run(**kwargs)` | Stage netboot configuration |

---

## Deployment & Wiring

- **Playbook**: `ai-master.yml` provisions the control plane, creates the venv, installs dependencies, and manages the `raphael.service` user systemd unit.
- **TTS Playbook**: `deploy_raphael_tts_ubuntu.yml` installs `espeak-ng`, `yt-dlp`, and Piper TTS with `onnxruntime-gpu` in a dedicated venv under `{{ piper_dir }}`.
- **Voice Migration**: `migrate-raphael-voice.yml` exports voice config to `raphael.onnx.json`.
- **Watchdog**: A 180 s background hang-watchdog is wired into task heartbeats and the ticket engine (commit `5bd72a6`).
- **Mutating tools** (`reset_sandbox`, `restart_service`, `create_tool`) require operator confirmation before execution. `create_tool` includes fence/think stripping and syntax retry hardening.
- **Node naming**: `pi4-worker-01` was renamed to `worker-01` across telemetry, triage, and inventory (commit `da25942`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:10 PM EST.*
