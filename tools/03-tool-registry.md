# Raphael Tool Registry

## Overview

The Raphael Tool Registry is the complete catalogue of callable tools available to the Raphael AI control plane. Each tool is a Python module in `~/lab-runner/tools/` exposing a `run()` function that Raphael can invoke during conversation. The registry spans infrastructure auditing, cluster monitoring, code surgery, knowledge management, and web search — all wired through a FastAPI control plane on `ai-master` and routed by a tier-classification system.

## Tier Routing (`router_triage.py`)

Before any tool fires, `router_triage.py` classifies the user prompt into one of three tiers:

| Tier | Trigger Examples | Backend Model |
|------|-----------------|---------------|
| CHAT | Greetings, short replies | `qwen2.5-3b-instruct` |
| CODE | Status checks, git ops, single-file scripts | 14B (z170n) |
| STRATEGY | Architecture, Ansible, multi-file surgery | 32B (agx-orin) |

Routing uses keyword triggers first, then falls back to a 3B model call (2.5 s timeout) for ambiguous prompts.

## Complete Tool Table

### Cluster Monitoring & Audit

| Tool | Signature | Purpose |
|------|-----------|---------|
| `cluster_health.py` | `run()` | Role-aware health check across all nodes |
| `cluster_temps.py` | `run()` | CPU/GPU temps (°C) across cluster |
| `cluster_uptime.py` | `run()` | Uptime + 1-min load average |
| `check_docker.py` | `run()` | Docker service status + running containers |
| `audit_node.py` | `run(hostname)` | Read-only baseline/disk audit on target node |
| `discover_nodes.py` | `run()` | LAN scan to discover SSH-accessible nodes |
| `hardware_inventory.py` | `run(node, refresh)` | Saved or live-probed hardware specs |
| `read_inventory.py` | `run()` | List all cluster machines from inventory.json |

### Code & Repo Operations

| Tool | Signature | Purpose |
|------|-----------|---------|
| `scout_and_surgery.py` | `run(repo, task)` | Multi-file patch via AST map → scout → draft |
| `grep_repo.py` | `run(repo, pattern, glob, context)` | Regex search across repos |
| `repo_map.py` | `run(repo)` | Full file list, AST functions, config keys |
| `read_file.py` | `run(path)` | Read local text/MD/YAML/Python file |
| `git_sync.py` | `run(repo, message)` | Stage, commit, push (non-destructive) |
| `restart_service.py` | `run(service, confirmed)` | Restart allowlisted service (raphael-web) |
| `create_tool.py` | `run(tool_name, spec)` | Draft a new read-only tool for approval |

### Knowledge & Wiki

| Tool | Signature | Purpose |
|------|-----------|---------|
| `rag_search.py` | `run(query)` | Semantic vector search (Qdrant on orin-nano) |
| `sync_rag.py` | `run(reset)` | Rebuild/update Qdrant RAG index |
| `wiki_read.py` | `run(page)` | List or read wiki.home Markdown pages |
| `wiki_write.py` | `run(page, content)` | Create/update wiki page + git commit |
| `wiki_search.py` | `run(keyword)` | Keyword search across OtterWiki .md pages |
| `wiki_manage.py` | `run(action, src, dst)` | Move/delete/reindex wiki pages |
| `curate_wiki.py` | `run(**kwargs)` | Wiki curation pipeline |
| `search_history.py` | `run(query, limit)` | Search past chat threads |
| `remember_fact.py` | `run(fact, confidence, evidence)` | Stage behavioral inference for approval |
| `save_skill.py` | `run(title, steps)` | Append runbook to SKILLS.md |

### External & Specialized

| Tool | Signature | Purpose |
|------|-----------|---------|
| `web_search.py` | `run(query)` | Public web search for docs/releases |
| `fetch_url.py` | `run(url)` | Extract readable text from URL |
| `vision_analyze.py` | `run(image_path, question)` | Image analysis via Qwen2.5-VL-7B on agx-orin |
| `update_topology_cfg.py` | `run(node, ...)` | Edit node services, mounts, alert thresholds |
| `stage_netboot.py` | `run(**kwargs)` | Stage netboot configuration |

## Deployment & Wiring

**Control Plane** — Deployed via `deploy_ai_master.yml` as a systemd user service (`raphael-web.service`) running Uvicorn on `ai-master`:

- **Unit**: `~/.config/systemd/user/raphael-web.service`
- **ExecStart**: `uvicorn web:app --host <web_host> --port <web_port>`
- **Restart**: always, 3 s delay

**AST Mapper** — Deployed on `orin-nano` via `deploy_mapper.yml`:

- **Service user**: `raphael` (system, nologin)
- **Install dir**: `/opt/raphael-mapper`
- **Port**: `8003`
- **Venv**: Python 3 virtualenv under install dir

**TTS Service** — Deployed on Ubuntu nodes via `deploy_raphael_tts_ubuntu.yml` with system deps: `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`.

**RAG Pipeline** — `sync_rag.py` indexes canonical Git files from `homelab-iac` and `lab-runner` into Qdrant on `orin-nano`. `rag_search.py` queries that index for architecture questions, IP/port layouts, and runbooks.

**Surgery Flow** — `scout_and_surgery.py` orchestrates a three-node pipeline: AST mapping on `orin-nano` → line-range scouting on `z170n` (14B) → patch drafting on `agx-orin` (32B) → unified diff staged for operator approval.

**Git Safety** — `git_sync.py` refuses any commit that deletes tracked files. `restart_service.py` requires explicit `confirmed: true` and operator confirmation before restarting `raphael-web`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:30 PM EST.*
