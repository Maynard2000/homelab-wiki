# Raphael Tool Registry

## Overview

The Raphael Tool Registry is the complete catalog of callable tools available to Raphael — the AI assistant operating across the homelab cluster. Each tool is a standalone Python module that exposes a single `run()` function, registered under a unique `TOOL_NAME`, and invoked by the router triage layer when a user prompt requires an action beyond plain conversation. The registry currently contains **27 tools** spanning cluster health monitoring, code surgery, knowledge management, deployment, media analysis, and user-profile learning.

---

## How the Registry Is Wired

### Router Triage → Tool Dispatch

Every user prompt hits `router_triage.py` first. The router classifies the prompt into one of three tiers:

| Tier | Trigger Examples | What Happens |
|:-----|:-----------------|:-------------|
| **CHAT** | Greetings, thanks, `@router`, `@3b` | Handled by `qwen2.5-3b-instruct` — no tool call. |
| **CODE** | `status`, `health`, `check`, `git`, `deploy`, `wiki`, `@14b`, `@tactician` | Routed to the 14B model on z170n, which may invoke a single tool. |
| **STRATEGY** | `architect`, `refactor`, `surgery`, `ansible`, `playbook`, `systemd`, `@32b`, `@strategist`, prompts ≥ 601 chars | Routed to the 32B model on agx-orin for multi-step planning and tool orchestration. |

If keyword triggers don't match, the router sends the prompt (truncated to 500 chars) to the 3B model at `ROUTER_URL/chat/completions` with a 2.5-second timeout and `max_tokens: 6`. The model replies with exactly one word — `CHAT`, `CODE`, or `STRATEGY` — which determines the downstream path.

### Tool Invocation Contract

Each tool module lives in the `tools/` directory of the `lab-runner` repo. The dispatcher imports the module, calls `run(**kwargs)`, and returns the result. Tools are strictly read-only by default; mutating tools (`create_tool`, `remember_fact`, `wiki_write`, `restart_service`) require explicit operator confirmation or staging for approval.

---

## Tool Categories

### Cluster Monitoring & Health

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `audit_node.py` | `audit_node` | `run(hostname)` | Read-only baseline audit on a target node — OS, packages, services (Alpine) or partition layout, disk consumers, Docker state (Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | `run()` | Docker service status and running containers across all cluster nodes. |
| `cluster_health.py` | `cluster_health` | `run()` | Fast, role-aware health check across every node in `inventory.json`. |
| `cluster_temps.py` | `cluster_temps` | `run()` | CPU and GPU temperatures (°C) across all discovered nodes. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Uptime and 1-minute load average for all nodes. |
| `discover_nodes.py` | `discover_nodes` | `run()` | LAN scan for SSH-accessible machines; detects OS, init system, hardware, RAM, GPU, Docker; updates `inventory.json` and `inventory.md`. |
| `read_inventory.py` | `read_inventory` | `run()` | Lists all known cluster machines with IPs, OS, hardware, RAM, GPUs from `inventory.json`. |

### Code & Repository Operations

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Drafts a new read-only homelab tool and stages it for operator approval. Only invoked on explicit user request. |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stages, commits, and pushes changes in `raphael` or `homelab-iac`. |
| `read_file.py` | `read_file` | `run(path)` | Reads a local text/Markdown/YAML/Python file inside `~/lab-runner` or `~/homelab-iac`. |
| `repo_map.py` | `repo_map` | `run(repo)` | Full file list, Python AST functions/routes, web contracts, YAML/JSON config keys of a repository. |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Multi-step code surgery: maps repo via orin-nano AST mapper, scouts target lines on z170n (14B), drafts patches on agx-orin (32B), stages unified diff for approval. |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restarts an allowlisted service (`raphael-web`) after patches. Requires operator confirmation. |

### Knowledge & Memory

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki (wiki.home) stored in Qdrant on orin-nano. |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuilds or incrementally updates the Qdrant RAG index on orin-nano from canonical Git files, skipping unchanged files. |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stages a learned behavioral inference into `profile_user.yaml` for operator approval. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Appends a validated multi-step runbook to `SKILLS.md` for future reuse. |

### Wiki (OtterWiki / wiki.home)

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `wiki_read.py` | `wiki_read` | `run(page)` | Lists all Markdown pages or reads a specific page from wiki.home. |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Creates or updates a Markdown page and commits it to Git. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all `.md` pages; returns matching snippets only. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename/delete pages, or trigger a Qdrant RAG re-index after refactoring. |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Automated wiki curation and page maintenance. |

### Web & Media

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetches and extracts readable plain text from an HTTP/HTTPS URL. |
| `web_search.py` | `web_search` | `run(query)` | Public web search for documentation, releases, or troubleshooting info. |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyzes images/screenshots/diagrams using Qwen2.5-VL-7B on agx-orin. |

### Deployment & Infrastructure

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Stages network boot configurations for cluster provisioning. |

---

## Deployment Architecture

### Services Deployed via Ansible

The homelab-iac repo contains playbooks that deploy Raphael's supporting services across cluster nodes:

| Service | Node | Port | Install Path | systemd Unit | Purpose |
|:--------|:-----|:-----|:-------------|:-------------|:--------|
| **Raphael AST Repo & Web Contract Mapper** | orin-nano | 8003 | `/opt/raphael-mapper` | `raphael-mapper` | Python AST analysis and web contract mapping for code surgery. |
| **Raphael TTS** | orin-nano | — | `/opt/piper` | `raphael-tts` | Text-to-speech via Piper (ONNX model `en_US-amy-medium`), with `ffmpeg`, `yt-dlp`, `espeak-ng` dependencies. |
| **Raphael Vision** | orin-nano | — | — | `raphael-vision.socket` | Socket-activated vision service for image analysis. |

### Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► CHAT / CODE / STRATEGY
    │                       │
    │ (CHAT)                │ (CODE or STRATEGY)
    ▼                       ▼
3B Model             14B or 32B Model
(no tools)                │
                          ▼
                   Tool Dispatcher ──► tools/<name>.py::run()
                          │
                          ▼
                   Result returned to user
```

### Key Infrastructure Dependencies

- **Qdrant** on orin-nano: Vector database powering `rag_search` and `sync_rag`.
- **orin-nano AST Mapper** (port 8003): Used by `scout_and_surgery` and `repo_map` for code analysis.
- **inventory.json**: Central node registry updated by `discover_nodes`, read by all cluster monitoring tools.
- **Git repos** (`lab-runner`, `homelab-iac`): Source of truth for tool code, playbooks, and wiki content.
- **profile_user.yaml**: Persistent user preference store written by `remember_fact`.
- **SKILLS.md**: Accumulated runbook library written by `save_skill`.

---

## Recent Changes

The latest Git activity touches `tools/_wiki_architect.py` (internal wiki architecture logic) and `tools/curate_wiki.py` (automated wiki curation), reflecting ongoing investment in self-documenting knowledge management within the registry.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:34 UTC.*
