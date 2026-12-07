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
| `audit_node.py` | `audit_node` | `run(hostname)` | Runs a safe read-only baseline and disk audit on a target node from inventory.json (checks OS/packages/services on Alpine, or partition layout, top disk consumers, and Docker df on Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | `run()` | Checks the status of Docker service and lists running containers on all cluster nodes. |
| `cluster_health.py` | `cluster_health` | `run()` | Run a fast, role-aware health check across all cluster nodes in inventory.json. |
| `cluster_temps.py` | `cluster_temps` | `run()` | Report CPU and GPU temperatures in Celsius across all discovered cluster nodes. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Reports uptime and 1-minute load average across all nodes. |
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Drafts a read-only homelab tool and stages it for approval. Only call when the user explicitly asks to create a new tool. |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Curate and organize wiki content. |
| `discover_nodes.py` | `discover_nodes` | `run()` | Scan the local LAN to discover SSH-accessible cluster nodes, detect OS, init system, hardware, RAM, GPU, and Docker status, and update inventory.json and inventory.md. |
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetch and extract readable plain text from a specific http/https URL. |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, and push changes in an allowed local repo ("raphael" or "homelab-iac"). |
| `grep_repo.py` | `grep_repo` | `run(repo, pattern, glob, context)` | Regex search across ~/homelab-iac or ~/lab-runner returning only matching lines with context. |
| `hardware_inventory.py` | `hardware_inventory` | `run(node, refresh)` | Read saved hardware specs (motherboard, BIOS, CPU, per-slot RAM/DIMM, GPU, NICs, SSD/HDD) or re-probe live over SSH. |
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file inside ~/lab-runner or ~/homelab-iac. |
| `read_inventory.py` | `read_inventory` | `run()` | List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from inventory.json. |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned behavioral inference or preference into profile_user.yaml for operator approval. |
| `repo_map.py` | `repo_map` | `run(repo)` | Inspect the full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repository. |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart an allowlisted service ("raphael-web") after patches. Requires operator confirmation. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Appends a validated multi-step runbook or workflow to SKILLS.md for future reuse. |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Map a repository via orin-nano AST mapper, scout target line ranges on z170n (14B), draft verified multi-file patches on agx-orin (32B), and stage a unified diff for user approval. |
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Stage network boot configurations. |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files, skipping unchanged files. |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze a local image, terminal screenshot, or technical diagram using Qwen2.5-VL-7B on agx-orin. |
| `web_search.py` | `web_search` | `run(query)` | Search the public web for up-to-date documentation, releases, or troubleshooting info. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename or delete Markdown pages in wiki.home, or trigger a Qdrant RAG re-index after refactoring. |
| `wiki_read.py` | `wiki_read` | `run(page)` | List all Markdown pages in wiki.home or read a specific page. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all .md pages in the OtterWiki repository on sandbox. |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create or update a Markdown page in wiki.home and commit it to Git. |

---

## Tool Categories at a Glance

| Category | Tools | Purpose |
|:---------|:------|:--------|
| **Cluster Health** | `cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, `audit_node` | Read-only monitoring of node status, temperatures, load, containers, and disk usage. |
| **Inventory & Discovery** | `discover_nodes`, `read_inventory`, `hardware_inventory` | LAN scanning, node enumeration, and detailed hardware specs (CPU, RAM, GPU, NICs, storage). |
| **Code & Repo** | `grep_repo`, `read_file`, `repo_map`, `scout_and_surgery`, `git_sync` | Source code navigation, AST mapping, multi-file patching, and Git operations. |
| **Knowledge & Wiki** | `wiki_read`, `wiki_write`, `wiki_search`, `wiki_manage`, `curate_wiki`, `rag_search`, `sync_rag` | Read/write/search OtterWiki pages, semantic vector search via Qdrant, and RAG index management. |
| **Deployment & Services** | `restart_service`, `stage_netboot`, `create_tool` | Service restarts, netboot staging, and new tool scaffolding. |
| **External & Media** | `fetch_url`, `web_search`, `vision_analyze` | URL fetching, public web search, and image/diagram analysis via vision model. |
| **Learning & Persistence** | `remember_fact`, `save_skill` | Stage user preferences into profile_user.yaml and save reusable runbooks to SKILLS.md. |

---

## Deployment & Data Flow

### Where Tools Live and Run

All 27 tool modules reside in `tools/` within the `lab-runner` repository on **z170n** (the primary runner node). The `_wiki_planner.py` module watches the `tools/` directory for changes and can trigger wiki page regeneration when tools are added or modified.

### RAG Index Pipeline

The `sync_rag.py` tool rebuilds or incrementally updates a **Qdrant** vector database hosted on **orin-nano**. It indexes canonical Git files from both `homelab-iac` and `lab-runner`, skipping unchanged files. The `rag_search.py` tool then queries this index for semantic search across playbooks, docs, and wiki content.

### Wiki System

Wiki pages are stored as Markdown files in an **OtterWiki** repository on **sandbox**, served at `http://wiki.home`. The `wiki_write.py` tool commits changes to Git; `wiki_manage.py` handles moves, deletes, and re-indexing. The `wiki_read.py` and `wiki_search.py` tools provide read-only access.

### AST Mapper Service

The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:21 AM EST.*
