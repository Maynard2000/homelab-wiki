# Raphael Tool Registry

## Overview

The Raphael Tool Registry is the complete catalog of callable tools available to Raphael — the AI assistant operating across the homelab cluster. Each tool is a standalone Python module that exposes a single `run()` function, registered under a unique `TOOL_NAME`, and invoked by the router triage layer when a user prompt requires an action beyond plain conversation. The registry currently contains **24 tools** spanning cluster health monitoring, code surgery, knowledge management, deployment, and media analysis.

---

## Tool Categories

### Cluster Monitoring & Health

| Tool | `TOOL_NAME` | What It Does |
|:-----|:------------|:-------------|
| `audit_node.py` | `audit_node` | Runs a read-only baseline audit on a target node — checks OS, packages, services (Alpine) or partition layout, disk consumers, and Docker state (Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | Reports Docker service status and lists running containers across all cluster nodes. |
| `cluster_health.py` | `cluster_health` | Fast, role-aware health check across every node listed in `inventory.json`. |
| `cluster_temps.py` | `cluster_temps` | Reports CPU and GPU temperatures (°C) across all discovered nodes. |
| `cluster_uptime.py` | `cluster_uptime` | Reports uptime and 1-minute load average for all nodes. |
| `discover_nodes.py` | `discover_nodes` | Scans the local LAN for SSH-accessible machines, detects OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. |
| `read_inventory.py` | `read_inventory` | Lists all known cluster machines with IPs, OS, hardware, RAM, and GPUs from `inventory.json`. |

### Code & Repository Operations

| Tool | `TOOL_NAME` | What It Does |
|:-----|:------------|:-------------|
| `create_tool.py` | `create_tool` | Drafts a new read-only homelab tool and stages it for operator approval. Only invoked on explicit user request. |
| `git_sync.py` | `git_sync` | Stages, commits, and pushes changes in the `raphael` or `homelab-iac` repo. |
| `read_file.py` | `read_file` | Reads a local text/Markdown/YAML/Python file inside `~/lab-runner` or `~/homelab-iac`. |
| `repo_map.py` | `repo_map` | Inspects a repository's full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys. |
| `scout_and_surgery.py` | `scout_and_surgery` | Multi-step code surgery: maps a repo via the orin-nano AST mapper, scouts target lines on z170n (14B), drafts patches on agx-orin (32B), and stages a unified diff for approval. |
| `restart_service.py` | `restart_service` | Restarts an allowlisted service (e.g., `raphael-web`) after patches. Requires explicit operator confirmation. |

### Knowledge & Wiki Management

| Tool | `TOOL_NAME` | What It Does |
|:-----|:------------|:-------------|
| `rag_search.py` | `rag_search` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki (wiki.home) stored in Qdrant on orin-nano. |
| `sync_rag.py` | `sync_rag` | Rebuilds or incrementally updates the Qdrant RAG index from canonical Git files, skipping unchanged files. |
| `wiki_read.py` | `wiki_read` | Lists or reads Markdown pages in wiki.home. |
| `wiki_write.py` | `wiki_write` | Creates or updates a Markdown page in wiki.home and commits to Git. |
| `wiki_search.py` | `wiki_search` | Keyword search across all `.md` pages in the OtterWiki repo; returns matching snippets only. |
| `wiki_manage.py` | `wiki_manage` | Moves, renames, or deletes wiki pages, or triggers a Qdrant re-index after refactoring. |
| `curate_wiki.py` | `curate_wiki` | Wiki curation utility (signature: `run(**kwargs)`). |
| `remember_fact.py` | `remember_fact` | Stages a learned behavioral inference or preference into `profile_user.yaml` for operator approval. |
| `save_skill.py` | `save_skill` | Appends a validated multi-step runbook to `SKILLS.md` for future reuse. |

### External & Media

| Tool | `TOOL_NAME` | What It Does |
|:-----|:------------|:-------------|
| `fetch_url.py` | `fetch_url` | Fetches and extracts readable plain text from an HTTP/HTTPS URL. |
| `web_search.py` | `web_search` | Searches the public web for documentation, releases, or troubleshooting info. |
| `vision_analyze.py` | `vision_analyze` | Analyzes images, terminal screenshots, or diagrams using Qwen2.5-VL-7B on agx-orin. |

### Deployment & Infrastructure

| Tool | `TOOL_NAME` | What It Does |
|:-----|:------------|:-------------|
| `stage_netboot.py` | `stage_netboot` | Stages netboot configuration (signature: `run(**kwargs)`). |

---

## How Routing Works

The `router_triage.py` module classifies every incoming prompt into one of three tiers before dispatching to a model:

| Tier | Model | Trigger Logic |
|:-----|:------|:--------------|
| **CHAT** | qwen2.5-3b-instruct | Greetings, acknowledgments, `@router`/`@3b` mentions. |
| **CODE** | 14B (z170n) | Single-file scripts, tool triggers (`status`, `health`, `deploy`, `git`, `wiki`, etc.), `@14b`/`@tactician` mentions. |
| **STRATEGY** | 32B/35B (agx-orin) | Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, `@32b`/`@strategist`/`@think` mentions, or prompts ≥601 characters. |

If keyword triggers are ambiguous, the router falls back to a lightweight LLM call against `ROUTER_URL` using qwen2.5-3b-instruct with a 2.5-second timeout and `max_tokens: 6` to get a single-word classification.

---

## Deployment Context

From the RAG snippets, key services backing these tools are deployed via Ansible playbooks:

- **Raphael TTS** (`raphael-tts`): Deployed to `/opt/piper` with a Python HTTP server (`server.py`) using Piper ONNX voices (`en_US-amy-medium.onnx`). Dependencies include `ffmpeg`, `yt-dlp`, `espeak-ng`, `onnxruntime-gpu`, and `numpy`. Runs as a systemd service on orin-nano.
- **Raphael AST/Web Mapper** (`raphael-mapper`): Deployed to `/opt/raphael-mapper` on orin-nano, listening on **port 8003**. Runs under a dedicated system user `raphael` with its own Python venv.
- **Raphael Vision** (`raphael-vision.socket`): A systemd socket-activated service on orin-nano, enabled alongside TTS.

All tools operate within the `~/lab-runner` working directory on the control node, reading from and writing to `~/homelab-iac` for infrastructure-as-code changes. The `inventory.json` file serves as the canonical node registry that most cluster-aware tools reference.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:26 UTC.*
