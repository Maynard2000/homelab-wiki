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

| Tool File | `TOOL_NAME` | Description |
|:----------|:------------|:------------|
| `audit_node.py` | `audit_node` | Runs a safe read-only baseline and disk audit on a target node from inventory.json (checks OS/packages/services on Alpine, or partition layout, top disk consumers, and Docker df on Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | Checks the status of Docker service and lists running containers on all cluster nodes. |
| `cluster_health.py` | `cluster_health` | Run a fast, role-aware health check across all cluster nodes in inventory.json. |
| `cluster_temps.py` | `cluster_temps` | Report CPU and GPU temperatures in Celsius across all discovered cluster nodes. |
| `cluster_uptime.py` | `cluster_uptime` | Reports uptime and 1-minute load average across all nodes. |
| `create_tool.py` | `create_tool` | Drafts a read-only homelab tool and stages it for approval. Only called when the user explicitly asks to create a new tool. |
| `curate_wiki.py` | `curate_wiki` | Curates and organizes wiki content (recently modified in Git). |
| `discover_nodes.py` | `discover_nodes` | Scans the local LAN to discover SSH-accessible cluster nodes, detects OS, init system, hardware, RAM, GPU, and Docker status, and updates inventory.json and inventory.md. |
| `fetch_url.py` | `fetch_url` | Fetch and extract readable plain text from a specific http/https URL. |
| `git_sync.py` | `git_sync` | Stage, commit, and push changes in an allowed local repo ("raphael" or "homelab-iac"). |
| `grep_repo.py` | `grep_repo` | Regex search across ~/homelab-iac or ~/lab-runner returning only matching lines with context. |
| `hardware_inventory.py` | `hardware_inventory` | Read saved hardware specs (motherboard, BIOS, CPU, per-slot RAM/DIMM, GPU, NICs, SSD/HDD) or re-probe live over SSH. |
| `rag_search.py` | `rag_search` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `read_file.py` | `read_file` | Read a local text/Markdown/YAML/Python file inside ~/lab-runner or ~/homelab-iac. |
| `read_inventory.py` | `read_inventory` | List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from inventory.json. |
| `remember_fact.py` | `remember_fact` | Stage a learned behavioral inference or preference into profile_user.yaml for operator approval. |
| `repo_map.py` | `repo_map` | Inspect the full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repository. |
| `restart_service.py` | `restart_service` | Restart an allowlisted service ("raphael-web") after patches. Requires operator confirmation. |
| `save_skill.py` | `save_skill` | Appends a validated multi-step runbook or workflow to SKILLS.md for future reuse. |
| `scout_and_surgery.py` | `scout_and_surgery` | Map a repository via orin-nano AST mapper, scout target line ranges on z170n (14B), draft verified multi-file patches on agx-orin (32B), and stage a unified diff for user approval. |
| `stage_netboot.py` | `stage_netboot` | Stage network boot configurations. |
| `sync_rag.py` | `sync_rag` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files, skipping unchanged files. |
| `vision_analyze.py` | `vision_analyze` | Analyze a local image, terminal screenshot, or technical diagram using Qwen2.5-VL-7B on agx-orin. |
| `web_search.py` | `web_search` | Search the public web for up-to-date documentation, releases, or troubleshooting info. |
| `wiki_manage.py` | `wiki_manage` | Move/rename or delete Markdown pages in wiki.home, or trigger a Qdrant RAG re-index after refactoring. |
| `wiki_read.py` | `wiki_read` | List all Markdown pages in wiki.home or read a specific page. |
| `wiki_search.py` | `wiki_search` | Read-only keyword search across all .md pages in the OtterWiki repository. |
| `wiki_write.py` | `wiki_write` | Create or update a Markdown page in wiki.home and commit it to Git. |

---

## Tool Categories at a Glance

| Category | Tools | Purpose |
|:---------|:------|:--------|
| **Cluster Monitoring** | `cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, `audit_node` | Real-time health, temperature, uptime, Docker status, and disk audits across nodes. |
| **Discovery & Inventory** | `discover_nodes`, `read_inventory`, `hardware_inventory` | LAN scanning, node registration, and hardware spec retrieval. |
| **Knowledge & Wiki** | `wiki_read`, `wiki_write`, `wiki_search`, `wiki_manage`, `rag_search`, `sync_rag`, `curate_wiki` | Full wiki lifecycle (read/write/search/reorganize) plus semantic vector search via Qdrant. |
| **Code & Repo** | `grep_repo`, `read_file`, `repo_map`, `scout_and_surgery`, `git_sync` | File inspection, regex search, AST mapping, multi-file patching, and Git operations. |
| **Deployment & Infra** | `restart_service`, `stage_netboot` | Service restarts and network boot staging. |
| **External & Media** | `web_search`, `fetch_url`, `vision_analyze` | Public web search, URL text extraction, and image/diagram analysis via vision model. |
| **Self-Improvement** | `create_tool`, `remember_fact`, `save_skill` | Tool creation, user-profile learning, and runbook saving — all staged for operator approval. |

---

## Deployment & Data Flow

### Wiki Planning & Watch Paths

The `_wiki_planner.py` module defines which files each wiki page watches for changes. For the Tool Registry page itself (`tools/03-tool-registry.md`), the planner watches the entire `tools/` directory and pulls `router_triage.py` as context, injecting a dynamically-generated `_tool_table()` into the page. This means any new tool added to `tools/` triggers a wiki re-curation pass.

### RAG Index Pipeline

`sync_rag.py` rebuilds or incrementally updates the Qdrant vector index on **orin-nano** from canonical Git files in both `homelab-iac` and `lab-runner`. The `rag_search.py` tool then queries that index for semantic retrieval. The wiki planner also watches `sync_rag.py` and `git_sync.py`, ensuring the RAG index stays fresh after any repo change.

### Infrastructure Services (Ansible-Deployed)

Several supporting services are deployed via Ansible playbooks from `homelab-iac`:

| Service | Host | Port | Install Path | Key Details |
|:--------|:-----|:-----|:-------------|:------------|
| **Raphael AST Mapper** | orin-nano | 8003 | `/opt/raphael-mapper` | Runs as system user `raphael` with its own Python venv. Used by `scout_and_surgery` and `repo_map` for AST analysis. |
| **Raphael TTS (Piper)** | Ubuntu node | — | `/opt/piper` | Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `onnxruntime-gpu`, `numpy`. Uses `en_US-amy-medium.onnx` voice model. Serves a `ThreadingHTTPServer` via `server.py`. |

Both services run under the dedicated `raphael` system user with `/usr/sbin/nologin` shell, isolated in their own virtual environments, and are managed

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 07:45 PM EST.*
