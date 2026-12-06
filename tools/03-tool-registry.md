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
| `cluster_health.py` | `cluster_health` | `run()` | Fast, role-aware health check across all nodes listed in `inventory.json`. |
| `cluster_temps.py` | `cluster_temps` | `run()` | CPU and GPU temperatures (°C) across all discovered nodes. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Uptime and 1-minute load average across all nodes. |
| `discover_nodes.py` | `discover_nodes` | `run()` | LAN scan to discover SSH-accessible nodes; detects OS, init system, hardware, RAM, GPU, Docker; updates `inventory.json` and `inventory.md`. |
| `read_inventory.py` | `read_inventory` | `run()` | Lists all known cluster machines, IPs, OS, hardware, RAM, and GPUs from `inventory.json`. |

### Code & Repository Operations

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, and push changes in `raphael` or `homelab-iac`. |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file inside `~/lab-runner` or `~/homelab-iac`. |
| `repo_map.py` | `repo_map` | `run(repo)` | Inspect full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repo. |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Multi-step code surgery: map repo via orin-nano AST mapper, scout target lines on z170n (14B), draft patches on agx-orin (32B), stage unified diff for approval. |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart an allowlisted service (e.g., `raphael-web`) after patches. Requires operator confirmation. |

### Knowledge & RAG

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files, skipping unchanged files. |
| `wiki_read.py` | `wiki_read` | `run(page)` | List or read Markdown pages in `wiki.home`. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all `.md` pages in the OtterWiki repo on sandbox. |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create or update a Markdown page in `wiki.home` and commit to Git. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename/delete pages or trigger a Qdrant RAG re-index. |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Wiki curation and organization tasks. |

### Web & External

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetch and extract readable plain text from an HTTP/HTTPS URL. |
| `web_search.py` | `web_search` | `run(query)` | Search the public web for documentation, releases, or troubleshooting info. |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze images/screenshots/diagrams using Qwen2.5-VL-7B on agx-orin. |

### Tooling & Self-Improvement

| Tool | `TOOL_NAME` | Signature | What It Does |
|:-----|:------------|:----------|:-------------|
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Draft a new read-only tool and stage it for operator approval. |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned behavioral inference into `profile_user.yaml` for approval. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Append a validated runbook/workflow to `SKILLS.md`. |
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Stage netboot provisioning tasks. |

---

## Deployment & Infrastructure

Several tools depend on services deployed via Ansible playbooks in `homelab-iac`:

| Service | Node | Port | Playbook | Purpose |
|:--------|:-----|:-----|:---------|:--------|
| `raphael-mapper` | orin-nano | 8003 | `deploy_mapper.yml` | AST repo & web contract mapper used by `repo_map` and `scout_and_surgery`. |
| `raphael-tts` | orin-nano | — | `deploy_raphael_tts_ubuntu.yml` | Piper-based TTS server (`/opt/piper/server.py`) using ONNX Runtime GPU. |
| `raphael-vision` | orin-nano | — | `deploy-orin-multimodal.yml` | Vision model socket service for `vision_analyze`. |
| Qdrant | orin-nano | — | (RAG index) | Vector store powering `rag_search` and `sync_rag`. |

The TTS service installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`), creates a Python venv with `numpy` and `onnxruntime-gpu`, deploys `server.py` using the `en_US-amy-medium` ONNX voice model, and is managed as a systemd unit (`raphael-tts.service`, `raphael-vision.socket`).

---

## Data Flow Summary

```
User Prompt
    │
    ▼
router_triage.py ──► CHAT ──► 3B model (direct reply)
    │
    ├──► CODE ──► 14B on z170n ──► single tool dispatch ──► result
    │
    └──► STRATEGY ──► 32B on agx-orin ──► multi-tool orchestration ──► result
```

All tool state (inventory, profiles, skills, wiki) is committed to Git repos (`lab-runner`, `homelab-iac`) and indexed into Qdrant for semantic retrieval.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:35 UTC.*
