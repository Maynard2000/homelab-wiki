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
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5-second timeout. The model returns a single word: CHAT, CODE, or STRATEGY.
4. **Default** — If the LLM call fails or times out, the system falls back to keyword matching, defaulting to STRATEGY for architecture terms or CODE otherwise.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node.py` | Read-only baseline/disk audit on a target node |
| `check_docker.py` | Docker service status + running containers across cluster |
| `cluster_health.py` | Fast, role-aware health check across all nodes |
| `cluster_temps.py` | CPU/GPU temperatures across all nodes |
| `cluster_uptime.py` | Uptime and 1-minute load average |
| `read_inventory.py` | List all cluster machines, IPs, OS, hardware from `inventory.json` |
| `discover_nodes.py` | Discover new nodes on the network |
| `hardware_inventory.py` | Full hardware spec inventory |
| `inspect_docker.py` | Read-only Docker inspection over SSH on a target node |
| `update_topology_cfg.py` | Track node services, mounts, alert thresholds on topology |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer.py` | Graph-augmented RAG audit of source files with symbol/import/reference indexing |
| `grep_repo.py` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `repo_map.py` | Full file list, AST functions/routes, web contracts, config keys |
| `git_sync.py` | Non-destructive stage, commit, tag, and push (refuses deletions) |
| `read_file.py` | Read local text/Markdown/YAML/Python files |
| `scout_and_surgery.py` | Multi-file code surgery workflow |
| `scan_source_directories.py` | Scan source directories for analysis |

### Knowledge & RAG

| Tool | Purpose |
|------|---------|
| `rag_search.py` | Search the RAG knowledge base (Qdrant-backed) |
| `sync_rag.py` | Sync documents to Qdrant vector store (now includes OtterWiki, sends deleted paths for incremental sync) |
| `remember_fact.py` | Persist a fact to long-term memory |
| `search_history.py` | Search conversation/command history |
| `save_skill.py` | Append validated runbooks to `SKILLS.md` |
| `wiki_read.py` | List or read Markdown pages on `wiki.home` |
| `wiki_write.py` | Create/update Markdown pages and commit to Git |
| `wiki_manage.py` | Move/rename/delete wiki pages or trigger Qdrant re-index |
| `wiki_search.py` | Search wiki content |
| `curate_wiki.py` | Curate and organize wiki content |

### Web & External

| Tool | Purpose |
|------|---------|
| `fetch_url.py` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `web_search.py` | Search the public web for documentation/releases |
| `vision_analyze.py` | Analyze images via Qwen2.5-VL-7B on `agx-orin` |

### Output & Spool

| Tool | Purpose |
|------|---------|
| `read_output.py` | Read line ranges from spooled logs in `/tmp/raphael_out/` |
| `search_output.py` | Search spooled command output |
| `du_disk_usage.py` | Disk usage analysis |

### Service & Deployment

| Tool | Purpose |
|------|---------|
| `restart_service.py` | Restart allowlisted services (e.g., `raphael-web`) after patches |
| `reset_sandbox.py` | Reset the sandbox environment |
| `stage_netboot.py` | Stage network boot configurations |
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Look up tool definitions |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The Raphael control plane is deployed via `deploy_ai_master.yml`. It installs a Python virtual environment, copies the `lab-runner` source, and registers a systemd unit that binds to `127.0.0.1` on the configured `raphael_port`. All tool modules are imported at startup and registered in the tool dispatch table.

### TTS Pipeline (`thinkpad-p53`)

The `deploy_raphael_tts_ubuntu.yml` playbook deploys a Piper-based text-to-speech server on `thinkpad-p53`. It installs `ffmpeg`, `espeak-ng`, `yt-dlp`, and downloads the `en_US-amy-medium` ONNX voice model to `/opt/piper`. The service runs from `/opt/raphael-tts`.

### AST Repo Mapper (`orin-nano`)

The `deploy_mapper.yml` playbook deploys `raphael-mapper` on `orin-nano` at port **8003**. It creates a dedicated system user `raphael`, sets up a Python venv in `/opt/raphael-mapper`, and registers a systemd service. This tool powers the `repo_map.py` and `code_audit_indexer.py` tools by providing AST parsing and web contract extraction.

### RAG Sync Flow

Recent commits show the RAG pipeline now:
- Includes **OtterWiki** in `sync_rag` and syncs Qdrant on every commit
- Sends **deleted document paths** during incremental sync (preventing stale vectors)
- Prepends matching `docs/LESSONS.md` entries in `rag_search` results when verified lessons match
- Keeps `rag_search` inline when verified lessons match (avoiding redundant lookups)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:49 PM EST.*
