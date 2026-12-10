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
3. **LLM fallback** — Short prompts with no keyword match are sent to `qwen2.5-3b-instruct` at `ROUTER_URL` with a 2.5 s timeout and `max_tokens: 6`. The model replies with a single tier word.
4. **Default** — If the LLM call fails or returns nothing parseable, the prompt falls back to CODE (or STRATEGY if strategy keywords are present).

---

## Complete Tool Table

### Infrastructure & Monitoring

| Tool | `TOOL_NAME` | Description |
|------|-------------|-------------|
| `audit_node.py` | `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker.py` | `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health.py` | `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps.py` | `cluster_temps` | CPU/GPU temperatures across all nodes |
| `cluster_uptime.py` | `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `discover_nodes.py` | `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage.py` | `du_disk_usage` | Sorted disk usage per directory on each node |
| `hardware_inventory.py` | `hardware_inventory` | Read or re-probe hardware specs (CPU, RAM, GPU, NICs) |
| `inspect_docker.py` | `inspect_docker` | Read-only Docker inspection on a specific node |
| `read_inventory.py` | `read_inventory` | List all cluster machines from inventory.json |
| `reset_sandbox.py` | `reset_sandbox` | Immutable overlayroot reset for sandbox node |
| `restart_service.py` | `restart_service` | Restart allowlisted service (raphael-web) after patches |
| `update_topology_cfg.py` | `update_topology_cfg` | Track services, mounts, alert thresholds per node |

### Code & Repository

| Tool | `TOOL_NAME` | Description |
|------|-------------|-------------|
| `code_audit_indexer.py` | `code_audit_indexer` | Graph-augmented RAG index of a source file for patching |
| `create_tool.py` | `create_tool` | Draft a new homelab tool and stage for approval |
| `git_sync.py` | `git_sync` | Stage, commit, tag, and push raphael/homelab-iac repos |
| `grep_repo.py` | `grep_repo` | Regex search across repos with context lines |
| `read_file.py` | `read_file` | Read a local text/YAML/Python file |
| `repo_map.py` | `repo_map` | Inspect file list, AST functions, routes, config keys |
| `scan_source_directories.py` | `scan_source_directories` | Scan source directories for analysis |
| `scout_and_surgery.py` | `scout_and_surgery` | Multi-file patch: AST map → scout → draft diff |

### Knowledge & Memory

| Tool | `TOOL_NAME` | Description |
|------|-------------|-------------|
| `rag_search.py` | `rag_search` | Semantic vector search across playbooks/docs in Qdrant |
| `remember_fact.py` | `remember_fact` | Stage a learned inference into profile_user.yaml |
| `save_skill.py` | `save_skill` | Append a validated runbook to SKILLS.md |
| `search_history.py` | `search_history` | Search past chat threads for decisions/commands |
| `sync_rag.py` | `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |

### Wiki (OtterWiki / wiki.home)

| Tool | `TOOL_NAME` | Description |
|------|-------------|-------------|
| `curate_wiki.py` | `curate_wiki` | Wiki curation operations |
| `wiki_manage.py` | `wiki_manage` | Move/rename/delete wiki pages or trigger re-index |
| `wiki_read.py` | `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_search.py` | `wiki_search` | Keyword search across all .md pages |
| `wiki_write.py` | `wiki_write` | Create/update a wiki page and commit to Git |

### Web & Vision

| Tool | `TOOL_NAME` | Description |
|------|-------------|-------------|
| `fetch_url.py` | `fetch_url` | Fetch readable plain text from an HTTP/HTTPS URL |
| `vision_analyze.py` | `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |
| `web_search.py` | `web_search` | Public web search for docs/releases/troubleshooting |

### Provisioning

| Tool | `TOOL_NAME` | Description |
|------|-------------|-------------|
| `stage_netboot.py` | `stage_netboot` | Stage netboot provisioning for new nodes |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The `ai-master.yml` Ansible playbook deploys the FastAPI control plane as a **user-level systemd unit**:

- **Working directory:** `{{ runner_dir }}` (i.e., `~/lab-runner`)
- **Virtualenv:** `{{ runner_dir }}/.venv` — Python venv with all tool dependencies
- **Process:** `uvicorn web:app` bound to `127.0.0.1:{{ raphael_port }}` (localhost only)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **User:** `ctrl_user` with `XDG_RUNTIME_DIR=/run/user/1000`
- **Boot:** `WantedBy=default.target`, enabled

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:11 AM EST.*
