# Raphael Tool Registry — Deep Dive

## Overview

The Raphael Tool Registry is the complete catalog of **27 callable tools** available to Raphael, the AI assistant operating across the homelab cluster. Each tool is a standalone Python module in the `tools/` directory of the `lab-runner` repo, exposing a single `run()` function registered under a unique `TOOL_NAME`. The registry spans cluster health monitoring, hardware inventory, code surgery, knowledge management, deployment, media analysis, and user-profile learning.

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

## Complete Tool Table

| Tool File | `TOOL_NAME` | Signature | Description |
|:-----------|:------------|:----------|:------------|
| `audit_node.py` | `audit_node` | `run(hostname)` | Safe read-only baseline and disk audit on a target node from inventory.json (OS/packages/services on Alpine, partition layout and Docker df on Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | `run()` | Checks Docker service status and lists running containers on all cluster nodes. |
| `cluster_health.py` | `cluster_health` | `run()` | Fast, role-aware health check across all cluster nodes in inventory.json. |
| `cluster_temps.py` | `cluster_temps` | `run()` | Reports CPU and GPU temperatures in Celsius across all discovered nodes. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Reports uptime and 1-minute load average across all nodes. |
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Drafts a new read-only homelab tool and stages it for approval. |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Curates and organizes wiki content. |
| `discover_nodes.py` | `discover_nodes` | `run()` | LAN scan to discover SSH-accessible nodes, detect OS, init system, hardware, RAM, GPU, Docker status; updates inventory.json and inventory.md. |
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetches and extracts readable plain text from an HTTP/HTTPS URL. |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, and push changes in an allowed local repo (`raphael` or `homelab-iac`). |
| `grep_repo.py` | `grep_repo` | `run(repo, pattern, glob, context)` | Regex search across repos returning matching lines with context. |
| `hardware_inventory.py` | `hardware_inventory` | `run(node, refresh)` | Read saved hardware specs or re-probe live over SSH. |
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file inside `~/lab-runner` or `~/homelab-iac`. |
| `read_inventory.py` | `read_inventory` | `run()` | List all known cluster machines, IPs, OS, hardware, RAM, and GPUs from inventory.json. |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned behavioral inference into profile_user.yaml for operator approval. |
| `repo_map.py` | `repo_map` | `run(repo)` | Inspect full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repo. |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart an allowlisted service (`raphael-web`) after patches. Requires operator confirmation. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Append a validated multi-step runbook to SKILLS.md for future reuse. |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Map repo via orin-nano AST mapper, scout targets on z170n (14B), draft patches on agx-orin (32B), stage unified diff for approval. |
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Stage network boot configurations. |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files. |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze images using Qwen2.5-VL-7B on agx-orin. |
| `web_search.py` | `web_search` | `run(query)` | Search the public web for documentation, releases, or troubleshooting info. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename/delete Markdown pages in wiki.home, or trigger Qdrant RAG re-index. |
| `wiki_read.py` | `wiki_read` | `run(page)` | List or read Markdown pages in wiki.home. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all `.md` pages in the OtterWiki repository. |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create or update a Markdown page in wiki.home and commit to Git. |

---

## Deployment & Infrastructure

### Wiki Generation Pipeline

The wiki pages themselves are generated by `_wiki_planner.py`, which defines a set of wiki slugs with associated RAG queries, source files, and watch paths. The Tool Registry page (`tools/03-tool-registry.md`) is configured to:

- **RAG query:** `"Raphael tools registry capabilities SSH Ansible Docker wiki"`
- **Source files:** `router_triage.py` (the dispatcher logic)
- **Extra context:** Dynamically injects the complete tool table via `_tool_table()`
- **Watch path:** `tools/` — any change in the tools directory triggers a wiki regeneration

### Service Deployment via Ansible

Services that Raphael manages are deployed through Ansible playbooks in `homelab-iac/playbooks/`. Key examples from the registry:

| Playbook | Target Host | Service | Port | Key Details |
|:---------|:-----------|:--------|:-----|:------------|
| `deploy_mapper.yml` | `orin-nano` | `raphael-mapper` | `8003` | Creates system user `raphael`, installs to `/opt/raphael-mapper`, sets up Python venv. |
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu nodes | Piper TTS server | — | Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `onnxruntime-gpu`, `numpy`; deploys `server.py` to `/opt/piper/`; uses `en_US-amy-medium.onnx` voice model. |

Both playbooks follow the same pattern: create a dedicated system user, set up directory structure under `/opt/`, create a Python virtual environment, install dependencies, and deploy the service script.

### Data Flow Summary

```
User Prompt
  → router_triage.py (classify: CHAT / CODE / STRATEGY)
    → 3B model (CHAT) | 14B on z170n (CODE) | 32B on agx-orin (STRATEGY)
      → tools/*.py run() dispatch
        → SSH to cluster nodes | Qdrant on orin-nano | Git repos | wiki.home
```

The `sync_rag.py` tool keeps the Qdrant vector index on orin-nano current by ingesting canonical files from both `homelab-iac` and `lab-runner` repos, skipping unchanged files for incremental updates. The `rag_search.py` tool then queries that index for semantic retrieval during tool execution and wiki generation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:14 UTC.*
