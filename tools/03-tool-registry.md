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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force a tier without LLM inference.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5 s timeout and `max_tokens: 6`. The model returns a single word: CHAT, CODE, or STRATEGY.
4. **Default** — On timeout or parse failure, falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Complete Tool Table

| Tool File | `TOOL_NAME` | Signature | Description |
|-----------|-------------|-----------|-------------|
| `audit_node.py` | `audit_node` | `run(hostname)` | Read-only baseline and disk audit on a target node |
| `check_docker.py` | `check_docker` | `run()` | Docker service status and running containers on all nodes |
| `cluster_health.py` | `cluster_health` | `run()` | Fast role-aware health check across all cluster nodes |
| `cluster_temps.py` | `cluster_temps` | `run()` | CPU and GPU temperatures across all nodes |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Uptime and 1-min load average across all nodes |
| `code_audit_indexer.py` | `code_audit_indexer` | `run(**kwargs)` | Graph-augmented RAG index of a source file for patching |
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Draft a new homelab tool and stage for approval |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Wiki curation operations |
| `discover_nodes.py` | `discover_nodes` | `run()` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage.py` | `du_disk_usage` | `run()` | Sorted disk usage per directory on each node |
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetch readable plain text from an HTTP/HTTPS URL |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, tag, and push in raphael or homelab-iac |
| `grep_repo.py` | `grep_repo` | `run(repo, pattern, glob, context)` | Regex search across repos, returns matching lines |
| `hardware_inventory.py` | `hardware_inventory` | `run(node, refresh)` | Read or re-probe hardware specs over SSH |
| `inspect_docker.py` | `inspect_docker` | `run()` | Read-only Docker inspection on a target node |
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across playbooks/docs/wiki in Qdrant |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file |
| `read_inventory.py` | `read_inventory` | `run()` | List all cluster machines, IPs, OS, hardware from inventory |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned inference into profile_user.yaml |
| `repo_map.py` | `repo_map` | `run(repo)` | Inspect file list, AST functions, routes, config keys |
| `reset_sandbox.py` | `reset_sandbox` | `run(**kwargs)` | Immutable overlayroot reset for sandbox node |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart allowlisted service after patches |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Append a validated runbook to SKILLS.md |
| `scan_source_directories.py` | `scan_source_directories` | `run(**kwargs)` | Scan source directories on cluster |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Map repo, scout targets, draft multi-file patches |
| `search_history.py` | `search_history` | `run(query, limit)` | Search past chat threads for prior decisions |
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Stage netboot configuration |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update Qdrant RAG index |
| `update_topology_cfg.py` | `update_topology_cfg` | `run(node, ...)` | Track node services, mounts, alert thresholds |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze images via Qwen2.5-VL-7B on agx-orin |
| `web_search.py` | `web_search` | `run(query)` | Public web search for docs and troubleshooting |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/delete wiki pages or trigger RAG re-index |
| `wiki_read.py` | `wiki_read` | `run(page)` | List or read Markdown pages in wiki.home |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Keyword search across all wiki .md pages |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create/update a wiki page and commit to Git |

---

## Deployment & Wiring

### Control Plane (`ai-master.yml`)

The `ai-master.yml` Ansible playbook deploys the Raphael control plane to `ai-master`:

- **Systemd unit**: User-level `raphael.service` under `ctrl_user`, `WantedBy=default.target`
- **Runtime**: `XDG_RUNTIME_DIR=/run/user/1000`, uvicorn bound to `127.0.0.1` on `{{ raphael_port }}`
-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:08 AM EST.*
