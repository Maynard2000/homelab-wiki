# Raphael Tool Registry

## Overview

The Raphael Tool Registry is the complete catalog of callable tools available to Raphael — the AI assistant operating across the homelab cluster. Each tool is a standalone Python module in the `tools/` directory of the `lab-runner` repo, exposing a single `run()` function registered under a unique `TOOL_NAME`. The registry currently contains **27 tools** spanning cluster health monitoring, hardware inventory, code surgery, knowledge management, deployment, media analysis, and user-profile learning.

---

## How the Registry Is Wired

### Router Triage → Tool Dispatch

Every user prompt hits `router_triage.py` first. The router classifies the prompt into one of three tiers using a layered decision process:

| Tier | Trigger Examples | What Happens |
|:-----|:-----------------|:-------------|
| **CHAT** | Greetings, thanks, `@router`, `@3b` | Handled by `qwen2.5-3b-instruct` — no tool call. |
| **CODE** | `status`, `health`, `check`, `git`, `deploy`, `wiki`, `hardware`, `inventory`, `@14b`, `@tactician` | Routed to the 14B model on z170n, which may invoke a single tool. |
| **STRATEGY** | `architect`, `refactor`, `surgery`, `ansible`, `playbook`, `systemd`, `@32b`, `@strategist`, prompts ≥ 601 chars | Routed to the 32B model on agx-orin for multi-step planning and tool orchestration. |

The classification logic in `router_triage.py` works in three passes:

1. **Explicit mentions** — `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` or prompts ≥ 601 characters → STRATEGY.
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `surgery`, `ansible`, `playbook`, `systemd`, etc.) and tool keywords (`hardware`, `status`, `health`, `deploy`, `wiki`, `restart`, `gpu`, etc.) short-circuit the model call.
3. **LLM fallback** — If no keyword matches, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` at `ROUTER_URL/chat/completions` with a 2.5-second timeout and `max_tokens: 6`. The model replies with exactly one word — `CHAT`, `CODE`, or `STRATEGY`. On failure, the router defaults to STRATEGY if strategy keywords are present, otherwise CODE.

### Tool Invocation Contract

The dispatcher imports the tool module, calls `run(**kwargs)`, and returns the result. Tools are strictly read-only by default; mutating tools (`create_tool`, `remember_fact`, `wiki_write`, `restart_service`) require explicit operator confirmation or staging for approval.

---

## Complete Tool Catalog

### Cluster Monitoring & Health

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `audit_node.py` | `audit_node` | `run(hostname)` | Read-only baseline audit on a target node — OS, packages, services (Alpine) or partition layout, disk consumers, Docker state (Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | `run()` | Docker service status and running containers across all cluster nodes. |
| `cluster_health.py` | `cluster_health` | `run()` | Fast, role-aware health check across all nodes in `inventory.json`. |
| `cluster_temps.py` | `cluster_temps` | `run()` | CPU and GPU temperatures in Celsius across all discovered nodes. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Uptime and 1-minute load average across all nodes. |
| `read_inventory.py` | `read_inventory` | `run()` | List all known cluster machines, IPs, OS, hardware, RAM, and GPUs from `inventory.json`. |

### Hardware Discovery & Inventory

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `discover_nodes.py` | `discover_nodes` | `run()` | LAN scan for SSH-accessible nodes; detects OS, init system, hardware, RAM, GPU, Docker status; updates `inventory.json` and `inventory.md`. |
| `hardware_inventory.py` | `hardware_inventory` | `run(node)` | SSH probe for motherboard, BIOS, CPU model/clocks, per-slot RAM/DIMM specs, GPU, NIC link speeds, SSD/HDD drives. Saves canonical reports to `~/homelab-iac/hardware/<node>.yaml`. |

### Code Surgery & Repository Intelligence

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Maps repo via orin-nano AST mapper, scouts target lines on z170n (14B), drafts patches on agx-orin (32B), stages unified diff for approval. |
| `repo_map.py` | `repo_map` | `run(repo)` | Full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repo. |
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Drafts a new read-only homelab tool and stages it for operator approval. |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, and push changes in `raphael` or `homelab-iac`. |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart an allowlisted service (`raphael-web`) after patches. Requires operator confirmation. |

### Knowledge & Wiki Management

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index from canonical Git files, skipping unchanged files. |
| `wiki_read.py` | `wiki_read` | `run(page)` | List or read Markdown pages in `wiki.home`. |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create or update a Markdown page and commit to Git. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all `.md` pages in the OtterWiki repo. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename/delete pages or trigger RAG re-index after refactoring. |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Wiki curation and organization. |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file inside `~/lab-runner` or `~/homelab-iac`. |
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetch and extract readable plain text from an HTTP/HTTPS URL. |
| `web_search.py` | `web_search` | `run(query)` | Search the public web for documentation, releases, or troubleshooting info. |

### User Profile & Skills

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned behavioral inference into `profile_user.yaml` for operator approval. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Append a validated multi-step runbook to `SKILLS.md` for future reuse. |

### Media & Vision

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze a local image or screenshot using Qwen2.5-VL-7B on agx-orin. |

### Deployment & Infrastructure

| Tool File | `TOOL_NAME` | Signature | What It Does |
|:----------|:------------|:----------|:-------------|
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Stage netboot configurations for cluster provisioning. |

---

## Deployment & Data Flow

### Ansible-Managed Services

Several Raphael services are deployed via Ansible playbooks in `homelab-iac/playbooks/`:

| Service | Target Node | Port | Install Dir | Key Dependencies |
|:--------|:-----------|:-----|:------------|:-----------------|
| **Raphael AST Mapper** (`deploy_mapper.yml`) | orin-nano | 8003 | `/opt/raphael-mapper` | Python venv, runs as system user `raphael` |
| **Raphael TTS** (`deploy_raphael_tts_ubuntu.yml`) | Ubuntu node | — | `/opt/piper` | `ffmpeg`, `yt-dlp`, `espeak-ng`, `onnxruntime-gpu`, `numpy`, Piper voices |

Both playbooks follow the same pattern: create a system user, set up directory structure, create a Python virtualenv, install dependencies, copy service code, and configure ownership.

### Wiki Auto-Generation

The `_wiki_planner.py` module defines a declarative page-generation pipeline. Each wiki page entry specifies:

- **`slug`** — output path (e.g., `tools/03-tool-registry.md`)
- **`rag_query`** — semantic search query to pull context from Qdrant
- **`files`** — source files to include (e.g., `router_triage.py`, all files in `tools/`)
- **`watch`** — file paths that trigger regeneration on change
- **`extra_context`** — dynamically computed content (e.g., the full tool table via `_tool_table()`)

This means the Tool Registry wiki page itself is auto-generated by watching the `tools/` directory and pulling live data from `router_triage.py` and the tool table.

### Data Flow Summary

```
User Prompt
  → router_triage.py (keyword match or 3B LLM classification)
    → CHAT: 3B model response only
    → CODE: 14B model on z170n → single tool dispatch → run(**kwargs)
    → STRATEGY: 32B model on agx-orin → multi

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:57 UTC.*
