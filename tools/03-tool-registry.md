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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the appropriate tier.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` with a 2.5-second timeout and `max_tokens: 6` to classify it.
4. **Default** — Falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Complete Tool Table

Tools are grouped by functional domain. All tools live in `~/lab-runner/tools/` and are invoked by the control plane's 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE).

### Infrastructure & Cluster Monitoring

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `audit_node.py` | `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker.py` | `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health.py` | `cluster_health` | Role-aware health check across all cluster nodes |
| `cluster_temps.py` | `cluster_temps` | CPU/GPU temperatures across all nodes |
| `cluster_uptime.py` | `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `hardware_inventory.py` | `hardware_inventory` | Hardware specs (RAM, DIMM, motherboard, GPU) |
| `read_inventory.py` | `read_inventory` | List all cluster machines, IPs, OS, hardware from inventory.json |
| `inspect_docker.py` | `inspect_docker` | Read-only Docker inspection over SSH on a target node |
| `discover_nodes.py` | `discover_nodes` | Discover and enumerate cluster nodes |
| `du_disk_usage.py` | `du_disk_usage` | Disk usage analysis |

### Code & Repository Operations

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `code_audit_indexer.py` | `code_audit_indexer` | Graph-augmented RAG audit of source files with symbol/import/reference indexing |
| `git_sync.py` | `git_sync` | Non-destructive stage, commit, tag, and push (refuses file deletions) |
| `grep_repo.py` | `grep_repo` | Regex search across homelab-iac or lab-runner repos |
| `read_file.py` | `read_file` | Read local text/Markdown/YAML/Python files |
| `repo_map.py` | `repo_map` | Full file list, AST functions/routes, web contracts, config keys |
| `scout_and_surgery.py` | `scout_and_surgery` | Multi-file code surgery operations |
| `scan_source_directories.py` | `scan_source_directories` | Scan source directories for analysis |

### Knowledge & RAG

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `rag_search.py` | `rag_search` | Search the RAG knowledge base |
| `sync_rag.py` | `sync_rag` | Sync documents to RAG (includes OtterWiki, sends deleted paths) |
| `remember_fact.py` | `remember_fact` | Persist a fact to long-term memory |
| `search_history.py` | `search_history` | Search conversation/command history |
| `save_skill.py` | `save_skill` | Append validated runbooks to SKILLS.md |

### Wiki Management

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `wiki_read.py` | `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_write.py` | `wiki_write` | Create/update Markdown pages and commit to Git |
| `wiki_manage.py` | `wiki_manage` | Move/rename/delete pages or trigger Qdrant re-index |
| `wiki_search.py` | `wiki_search` | Search wiki pages |
| `curate_wiki.py` | `curate_wiki` | Curate and organize wiki content |

### Web, Output & Utilities

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `web_search.py` | `web_search` | Public web search for docs, releases, troubleshooting |
| `fetch_url.py` | `fetch_url` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `read_output.py` | `read_output` | Read line ranges from spooled logs in /tmp/raphael_out/ |
| `search_output.py` | `search_output` | Search spooled command output |
| `vision_analyze.py` | `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |
| `restart_service.py` | `restart_service` | Restart allowlisted service (requires operator confirmation) |
| `update_topology_cfg.py` | `update_topology_cfg` | Track node services, mounts, alert thresholds on topology |
| `create_tool.py` | `create_tool` | Create new tool modules |
| `find_tool.py` | `find_tool` | Find and locate tools in the registry |
| `reset_sandbox.py` | `reset_sandbox` | Reset the sandbox environment |
| `stage_netboot.py` | `stage_netboot` | Stage netboot/PXE provisioning artifacts |

---

## Deployment & Wiring

### Control Plane (ai-master)

The Raphael control plane is deployed via `deploy_ai_master.yml` (Ansible). It installs a Python virtual environment, copies the `lab-runner` source tree, and creates a user-level systemd unit that binds uvicorn to `127.0.0.1` on the configured `raphael_port`. The service auto-restarts on failure.

### TTS Pipeline (thinkpad-p53)

A separate playbook `deploy_raphael_tts_ubuntu.yml` deploys a Piper-based text-to-speech server on `thinkpad-p53`. It installs

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:37 PM EST.*
