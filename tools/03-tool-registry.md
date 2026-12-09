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

Routing uses keyword triggers first, then falls back to a 3B model call (2.5 s timeout) for ambiguous prompts. Explicit overrides like `@router`, `@14b`, or `@32b` bypass heuristics entirely.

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
| `create_tool.py` | `run(tool_name, spec)` | Draft a new tool and stage for approval |
| `git_sync.py` | `run(repo, message)` | Stage, commit, tag & push (no deletes) |
| `grep_repo.py` | `run(repo, pattern, glob, context)` | Regex search across repos |
| `read_file.py` | `run(path)` | Read local text/YAML/Python file |
| `repo_map.py` | `run(repo)` | Full file list, AST functions, web contracts |
| `scout_and_surgery.py` | `run(repo, task)` | Map → scout → draft patches → stage diff |
| `restart_service.py` | `run(service, confirmed)` | Restart allowlisted service (raphael-web) |

### Knowledge & Memory

| Tool | Signature | Purpose |
|------|-----------|---------|
| `rag_search.py` | `run(query)` | Semantic vector search (Qdrant on orin-nano) |
| `sync_rag.py` | `run(reset)` | Rebuild or incrementally update RAG index |
| `remember_fact.py` | `run(fact, confidence, evidence)` | Stage behavioral inference for approval |
| `save_skill.py` | `run(title, steps)` | Append validated runbook to SKILLS.md |
| `search_history.py` | `run(query, limit)` | Search past chat threads for decisions |

### Wiki (OtterWiki / wiki.home)

| Tool | Signature | Purpose |
|------|-----------|---------|
| `wiki_read.py` | `run(page)` | List or read a Markdown page |
| `wiki_write.py` | `run(page, content)` | Create/update page and commit to Git |
| `wiki_search.py` | `run(keyword)` | Keyword search across all .md pages |
| `wiki_manage.py` | `run(action, src, dst)` | Move/delete pages or trigger re-index |
| `curate_wiki.py` | `run(**kwargs)` | Wiki curation operations |

### Web & Vision

| Tool | Signature | Purpose |
|------|-----------|---------|
| `web_search.py` | `run(query)` | Public web search for docs/releases |
| `fetch_url.py` | `run(url)` | Extract readable text from a URL |
| `vision_analyze.py` | `run(image_path, question)` | Image analysis via Qwen2.5-VL-7B |

### Topology & Provisioning

| Tool | Signature | Purpose |
|------|-----------|---------|
| `update_topology_cfg.py` | `run(node, ...)` | Edit node services, mounts, alerts |
| `stage_netboot.py` | `run(**kwargs)` | Stage network boot configuration |

## Deployment & Wiring

The control plane runs as a systemd user service (`raphael-web.service`) on `ai-master`, launched via Uvicorn:

```
ExecStart=<venv>/bin/uvicorn web:app --host <web_host> --port <web_port>
```

Deployed by the Ansible playbook `deploy_ai_master.yml`. The AST mapper service (`raphael-mapper`) runs on `orin-nano` at port **8003**, deployed by `deploy_mapper.yml` under `/opt/raphael-mapper` with its own Python venv and system user.

Recent commits added a wiki guard linter (`_wiki_guard.py`) enforcing max 4-column mobile tables and centralized path/markdown linting, plus a harness cap of 2 consecutive tool parse/lint errors before aborting.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:37 PM EST.*
