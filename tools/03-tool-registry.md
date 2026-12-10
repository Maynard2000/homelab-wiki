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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force their respective tiers.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout and `max_tokens: 6`. The model replies with a single tier word.
4. **Default** — Falls back to STRATEGY if strategy keywords exist, otherwise CODE.

Recent commits added routing of heavy audit/scan tasks to the 65K-context agx-orin backend and an agent mutation confirmation gate that inherits prior user intent on confirmation turns.

---

## Complete Tool Table

### Infrastructure & Cluster Monitoring

| Tool | Function | Purpose |
|------|----------|---------|
| `audit_node.py` | `run(hostname)` | Read-only baseline/disk audit on target node |
| `check_docker.py` | `run()` | Docker service + container status on all nodes |
| `cluster_health.py` | `run()` | Role-aware health check across inventory |
| `cluster_temps.py` | `run()` | CPU/GPU temperatures across all nodes |
| `cluster_uptime.py` | `run()` | Uptime + 1-min load average across nodes |
| `discover_nodes.py` | `run()` | LAN scan to discover SSH-accessible nodes |
| `du_disk_usage.py` | `run()` | Sorted disk usage per directory on nodes |
| `hardware_inventory.py` | `run(node, refresh)` | Read or re-probe hardware specs via SSH |
| `read_inventory.py` | `run()` | List all cluster machines from inventory.json |
| `update_topology_cfg.py` | `run(node, ...)` | Track services, mounts, alert thresholds |

### Code & Repository Operations

| Tool | Function | Purpose |
|------|----------|---------|
| `code_audit_indexer.py` | `run(**kwargs)` | Graph-augmented RAG audit of source files |
| `grep_repo.py` | `run(repo, pattern, ...)` | Regex search across repos with context |
| `read_file.py` | `run(path)` | Read local text/YAML/Python files |
| `repo_map.py` | `run(repo)` | Full file list, AST functions, config keys |
| `scout_and_surgery.py` | `run(repo, task)` | Multi-file patch via AST mapper + 32B |
| `scan_source_directories.py` | `run(**kwargs)` | Hardware-agnostic source directory scan |
| `git_sync.py` | `run(repo, message)` | Stage, commit, tag, push (non-destructive) |
| `restart_service.py` | `run(service, confirmed)` | Restart allowlisted service after patches |
| `create_tool.py` | `run(tool_name, spec)` | Draft a new homelab tool for approval |

### Knowledge, Memory & Wiki

| Tool | Function | Purpose |
|------|----------|---------|
| `rag_search.py` | `run(query)` | Semantic vector search via Qdrant on orin-nano |
| `sync_rag.py` | `run(reset)` | Rebuild/update Qdrant RAG index from Git |
| `search_history.py` | `run(query, limit)` | Search past chat threads for decisions |
| `remember_fact.py` | `run(fact, confidence, ...)` | Stage behavioral inference for approval |
| `save_skill.py` | `run(title, steps)` | Append validated runbook to SKILLS.md |
| `wiki_read.py` | `run(page)` | List or read wiki.home Markdown pages |
| `wiki_write.py` | `run(page, content)` | Create/update wiki page + Git commit |
| `wiki_search.py` | `run(keyword)` | Keyword search across OtterWiki .md pages |
| `wiki_manage.py` | `run(action, src, dst)` | Move/delete/reindex wiki pages |
| `curate_wiki.py` | `run(**kwargs)` | Wiki curation operations |

### Web, Vision & Networking

| Tool | Function | Purpose |
|------|----------|---------|
| `web_search.py` | `run(query)` | Public web search for docs/releases |
| `fetch_url.py` | `run(url)` | Extract readable text from a URL |
| `vision_analyze.py` | `run(image_path, question)` | Image analysis via Qwen2.5-VL-7B on agx-orin |
| `stage_netboot.py` | `run(**kwargs)` | Stage netboot configuration |

---

## Deployment & Wiring

The entire stack is deployed via the `ai-master.yml` Ansible playbook:

- **Service unit**: User-level systemd (`raphael.service`) under `ctrl_user`, with `XDG_RUNTIME_DIR=/run/user/1000`.
- **Process**: Uvicorn serving the FastAPI `web:app` on `127.0.0.1:{{ raphael_port }}` (localhost-only, no external exposure).
- **Restart policy**: `Restart=always`, `RestartSec=3` — ensures the control plane self-heals on crash.
- **Retired services**: Hermes and SkillClaw are explicitly `enabled: false` / `state: stopped` to prevent conflicts.
- **TTS companion**: A separate `deploy_raphael_tts_ubuntu.yml` playbook provisions Piper TTS with `onnxruntime-gpu`, voice models, and a dedicated virtualenv in `{{ piper_dir }}`.
- **Tool invocation flow**: User prompt → `router_triage.py` tier classification → tier-appropriate model backend → tool dispatch via `run()` → result returned to user. Mutation tools (`git_sync`, `restart_service`, `remember_fact`, `create_tool`) require explicit operator confirmation before execution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:20 AM EST.*
