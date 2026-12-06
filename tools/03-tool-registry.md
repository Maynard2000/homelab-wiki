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
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | Drafts a read-only homelab tool and stages it for approval. |
| `curate_wiki.py` | `curate_wiki` | `run(**kwargs)` | Wiki curation operations. |
| `discover_nodes.py` | `discover_nodes` | `run()` | Scan the local LAN to discover SSH-accessible cluster nodes, detect OS, init system, hardware, RAM, GPU, and Docker status, and update inventory.json and inventory.md. |
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetch and extract readable plain text from a specific http/https URL. |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, and push changes in an allowed local repo ("raphael" or "homelab-iac"). |
| `grep_repo.py` | `grep_repo` | `run(repo, pattern, glob, context)` | Regex search across ~/homelab-iac or ~/lab-runner returning only matching lines with context. |
| `hardware_inventory.py` | `hardware_inventory` | `run(node, refresh)` | Read saved hardware specs or re-probe live over SSH. |
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file inside ~/lab-runner or ~/homelab-iac. |
| `read_inventory.py` | `read_inventory` | `run()` | List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from inventory.json. |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned behavioral inference into profile_user.yaml for operator approval. |
| `repo_map.py` | `repo_map` | `run(repo)` | Inspect the full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repository. |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart an allowlisted service ("raphael-web") after patches. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Appends a validated multi-step runbook to SKILLS.md for future reuse. |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Map a repository via orin-nano AST mapper, scout target line ranges on z170n (14B), draft verified multi-file patches on agx-orin (32B), and stage a unified diff for user approval. |
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` | Netboot staging operations. |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files. |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze a local image using Qwen2.5-VL-7B on agx-orin. |
| `web_search.py` | `web_search` | `run(query)` | Search the public web for up-to-date documentation or troubleshooting info. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename or delete Markdown pages in wiki.home, or trigger a Qdrant RAG re-index. |
| `wiki_read.py` | `wiki_read` | `run(page)` | List all Markdown pages in wiki.home or read a specific page. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all .md pages in the OtterWiki repository. |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create or update a Markdown page in wiki.home and commit it to Git. |

---

## Tool Categories in Plain English

### Cluster Health & Monitoring
Tools like `cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, and `audit_node` give Raphael eyes on the physical infrastructure. They SSH into nodes listed in `inventory.json`, run read-only commands, and return structured results — temperatures, load averages, Docker container states, disk usage, and OS-level package audits.

### Hardware Inventory
`discover_nodes` scans the LAN for SSH-accessible machines and fingerprints their hardware (CPU, RAM slots, GPU, NICs, init system). `hardware_inventory` reads or re-probes saved specs. `read_inventory` provides a quick listing from the cached `inventory.json`.

### Code Surgery & Repository Intelligence
`scout_and_surgery` is the flagship multi-step tool: it maps a repo via the AST mapper on orin-nano, scouts target lines on z170n, drafts patches on agx-orin, and stages a unified diff. Supporting tools include `repo_map` (AST/route inspection), `grep_repo` (regex search), `read_file` (local file reads), and `git_sync` (commit and push).

### Knowledge & Wiki Management
`rag_search` performs semantic vector search against Qdrant on orin-nano. The wiki tools (`wiki_read`, `wiki_search`, `wiki_write`, `wiki_manage`, `curate_wiki`) manage the OtterWiki at wiki.home. `sync_rag` rebuilds or incrementally updates the Qdrant index from canonical Git files. `fetch_url` and `web_search` pull external documentation.

### Deployment & Service Control
`restart_service` restarts allowlisted services (currently `raphael-web`) after operator confirmation. `stage_netboot` handles netboot staging. Deployment of supporting services is managed via Ansible playbooks in `homelab-iac`.

### Learning & Skill Persistence
`remember_fact` stages behavioral inferences into `profile_user.yaml` for approval. `save_skill` appends validated runbooks to `SKILLS.md`. `create_tool` drafts entirely new tools and stages them for operator review.

---

## Deployment & Infrastructure Wiring

### Ansible-Managed Services

The homelab uses Ansible playbooks in `homelab-iac/` to deploy and configure supporting services:

| Playbook | Target Host | Service | Port | Install Dir |
|:---------|:-----------|:--------|:-----|:------------|
| `deploy_mapper.yml` | orin-nano | `raphael-mapper` | 8003 | `/opt/raphael-mapper` |
| `deploy_raphael_tts_ubuntu.yml` | (Ubuntu node) | Raphael TTS (Piper) | — | `/opt/piper` |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) runs on orin-nano as a systemd service under the `raphael` system user. It creates a Python virtual environment at `/opt/raphael-mapper/venv` and listens on port **8003**.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:27 UTC.*
