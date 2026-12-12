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
| CODE | Status checks, git ops, single-file scripts | 14B (`z170n`) |
| STRATEGY | Architecture, Ansible, multi-file surgery | 32B (`agx-orin`) |

Routing logic follows a strict cascade:

1. **Explicit overrides** — `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY. Prompts ≥ 601 characters auto-escalate to STRATEGY.
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) are matched against the lowercased prompt.
3. **Short-prompt heuristic** — Prompts ≤ 4 words with no known target hostnames or file extensions default to CHAT.
4. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the router's `/chat/completions` endpoint with a 2.5-second timeout. The model returns exactly one tier word.
5. **Final default** — On timeout or parse failure, the system falls back to keyword re-check, then defaults to CODE.

---

## Tool Catalogue by Domain

### Infrastructure & Cluster Monitoring

| Tool | Purpose | Key Args |
|------|---------|----------|
| `audit_node.py` | Read-only OS/disk baseline on a node | `hostname` |
| `check_docker.py` | Docker status + containers on all nodes | — |
| `cluster_health.py` | Role-aware health check across cluster | — |
| `cluster_temps.py` | CPU/GPU temps (°C) across nodes | — |
| `cluster_uptime.py` | Uptime + 1-min load average | — |
| `read_inventory.py` | List all nodes, IPs, OS, RAM, GPUs | — |
| `discover_nodes.py` | Discover new nodes on the network | — |
| `hardware_inventory.py` | Hardware specs (DIMM, board, etc.) | — |
| `inspect_docker.py` | SSH-based Docker inspection on a node | `hostname`, `container` |
| `du_disk_usage.py` | Disk usage breakdown | — |

### Code & Repository Operations

| Tool | Purpose | Key Args |
|------|---------|----------|
| `code_audit_indexer.py` | Graph-augmented RAG index of a source file | `path`, `query` |
| `grep_repo.py` | Regex search across repos with context | `repo`, `pattern` |
| `git_sync.py` | Stage, commit, tag, push (non-destructive) | `repo`, `message` |
| `read_file.py` | Read local text/YAML/Python files | `path` |
| `repo_map.py` | AST functions, routes, config keys | `repo` |
| `scout_and_surgery.py` | Multi-file code surgery | — |
| `scan_source_directories.py` | Scan source trees for patterns | — |

### Knowledge & Memory

| Tool | Purpose | Key Args |
|------|---------|----------|
| `rag_search.py` | Vector similarity search over indexed docs | — |
| `remember_fact.py` | Persist a fact to long-term memory | — |
| `search_history.py` | Search past conversation history | — |
| `sync_rag.py` | Re-index RAG (includes OtterWiki, deleted paths) | — |
| `save_skill.py` | Append a runbook to SKILLS.md | `title`, `steps` |

### Wiki Management (`wiki.home`)

| Tool | Purpose | Key Args |
|------|---------|----------|
| `wiki_read.py` | List or read a Markdown page | `page` |
| `wiki_write.py` | Create/update a page, commit to Git | `page`, `content` |
| `wiki_manage.py` | Move/delete pages or trigger re-index | `action`, `src` |
| `wiki_search.py` | Search wiki content | — |
| `curate_wiki.py` | Automated wiki curation | — |

### Web, Vision & Output

| Tool | Purpose | Key Args |
|------|---------|----------|
| `web_search.py` | Public web search for docs/releases | `query` |
| `fetch_url.py` | Extract readable text from a URL | `url` |
| `vision_analyze.py` | Image analysis via Qwen2.5-VL-7B on `agx-orin` | `image_path`, `question` |
| `read_output.py` | Read spooled logs in `/tmp/raphael_out/` | `path`, `start_line` |
| `search_output.py` | Search spooled command output | — |

### Service & Topology Management

| Tool | Purpose | Key Args |
|------|---------|----------|
| `restart_service.py` | Restart allowlisted service (requires confirmation) | `service`, `confirmed` |
| `update_topology_cfg.py` | Edit node roles, services, mounts, alerts | `node`, `metric`, `warn` |
| `reset_sandbox.py` | Reset sandbox environment | — |
| `stage_netboot.py` | Stage PXE/netboot artifacts | — |

### Tool Lifecycle

| Tool | Purpose |
|------|---------|
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Search the registry for matching tools |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) is deployed by `deploy_ai_master.yml`. It binds to `127.0.0.1` on the configured `raphael_port`, accessible only locally. The systemd unit ensures the service restarts on failure and starts at boot.

### AST Repo Mapper (`orin-nano`)

Deployed by `deploy_mapper.yml` to `orin-nano` on port **8003** as a system service (`raphael-mapper`). It runs under a dedicated `raphael` system user with a Python venv at `/opt/raphael-mapper/venv`. This service provides the AST/repo-map intelligence that `repo_map.py` and `code_audit_indexer.py` consume.

### TTS Pipeline (`thinkpad-p53`)

Deployed by `deploy_raphael_tts_ubuntu.yml` to `thinkpad-p53`. It installs Piper TTS with the `en_US-amy-medium

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:28 PM EST.*
