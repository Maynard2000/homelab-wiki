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
| `audit_node.py` | `audit_node` | Runs a safe read-only baseline and disk audit on a target node from `inventory.json` (checks OS/packages/services on Alpine, or partition layout, top disk consumers, and Docker df on Debian/Ubuntu). |
| `check_docker.py` | `check_docker` | Checks the status of Docker service and lists running containers on all cluster nodes. |
| `cluster_health.py` | `cluster_health` | Run a fast, role-aware health check across all cluster nodes in `inventory.json`. |
| `cluster_temps.py` | `cluster_temps` | Report CPU and GPU temperatures in Celsius across all discovered cluster nodes. |
| `cluster_uptime.py` | `cluster_uptime` | Reports uptime and 1-minute load average across all nodes. |
| `create_tool.py` | `create_tool` | Drafts a read-only homelab tool and stages it for approval. Only called when the user explicitly asks to create a new tool. |
| `curate_wiki.py` | `curate_wiki` | Curates and organizes wiki content. |
| `discover_nodes.py` | `discover_nodes` | Scans the local LAN to discover SSH-accessible cluster nodes, detects OS, init system, hardware, RAM, GPU, and Docker status, and updates `inventory.json` and `inventory.md`. |
| `fetch_url.py` | `fetch_url` | Fetch and extract readable plain text from a specific HTTP/HTTPS URL. |
| `git_sync.py` | `git_sync` | Stage, commit, and push changes in an allowed local repo (`raphael` or `homelab-iac`). |
| `grep_repo.py` | `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` returning only matching lines with context — a token-efficient alternative to reading many full files. |
| `hardware_inventory.py` | `hardware_inventory` | Read saved hardware specs (motherboard, BIOS, CPU, per-slot RAM/DIMM, GPU, NICs, SSD/HDD) or re-probe live over SSH. |
| `rag_search.py` | `rag_search` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki stored in Qdrant on orin-nano. |
| `read_file.py` | `read_file` | Read a local text/Markdown/YAML/Python file inside `~/lab-runner` or `~/homelab-iac`. |
| `read_inventory.py` | `read_inventory` | List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from `inventory.json`. |
| `remember_fact.py` | `remember_fact` | Stage a learned behavioral inference or preference into `profile_user.yaml` for operator approval. |
| `repo_map.py` | `repo_map` | Inspect the full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repository. |
| `restart_service.py` | `restart_service` | Restart an allowlisted service (`raphael-web`) after patches. Requires operator confirmation. |
| `save_skill.py` | `save_skill` | Appends a validated multi-step runbook or workflow to `SKILLS.md` for future reuse. |
| `scout_and_surgery.py` | `scout_and_surgery` | Map a repository via orin-nano AST mapper, scout target line ranges on z170n (14B), draft verified multi-file patches on agx-orin (32B), and stage a unified diff for user approval. |
| `stage_netboot.py` | `stage_netboot` | Stage network boot configurations. |
| `sync_rag.py` | `sync_rag` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files, skipping unchanged files. |
| `vision_analyze.py` | `vision_analyze` | Analyze a local image, terminal screenshot, or technical diagram using Qwen2.5-VL-7B on agx-orin. |
| `web_search.py` | `web_search` | Search the public web for up-to-date documentation, releases, or troubleshooting info. |
| `wiki_manage.py` | `wiki_manage` | Move/rename or delete Markdown pages in `http://wiki.home`, or trigger a Qdrant RAG re-index after refactoring. |
| `wiki_read.py` | `wiki_read` | List all Markdown pages in `http://wiki.home` or read a specific page. |
| `wiki_search.py` | `wiki_search` | Read-only keyword search across all `.md` pages in the OtterWiki repository on sandbox. |
| `wiki_write.py` | `wiki_write` | Create or update a Markdown page in `http://wiki.home` and commit it to Git. |

---

## Tool Categories at a Glance

| Category | Tools | Primary Node |
|:---------|:------|:-------------|
| **Cluster Health** | `cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, `audit_node` | All nodes via SSH |
| **Inventory & Hardware** | `discover_nodes`, `read_inventory`, `hardware_inventory` | LAN scan + SSH |
| **Code & Repo** | `grep_repo`, `read_file`, `repo_map`, `scout_and_surgery`, `git_sync` | z170n, agx-orin, orin-nano |
| **Knowledge & Wiki** | `wiki_read`, `wiki_write`, `wiki_search`, `wiki_manage`, `rag_search`, `sync_rag`, `curate_wiki` | orin-nano (Qdrant), sandbox (OtterWiki) |
| **Deployment & Services** | `restart_service`, `stage_netboot` | Target nodes |
| **Media & External** | `vision_analyze`, `fetch_url`, `web_search` | agx-orin (vision), internet |
| **Self-Improvement** | `create_tool`, `remember_fact`, `save_skill` | lab-runner (staged) |

---

## Deployment & Data Flow

### Wiki Generation Pipeline

The wiki pages themselves are generated by `_wiki_planner.py`, which defines a set of page specs. Each spec includes a `slug`, `title`, a `rag_query` for semantic retrieval, a list of canonical source files, and a `watch` list of paths that trigger regeneration. For example, the Tool Registry page (`tools/03-tool-registry.md`) watches the entire `tools/` directory and pulls context from `router_triage.py` plus a dynamically generated tool table via `_tool_table()`.

### RAG Index Sync

The `sync_rag` tool rebuilds or incrementally updates the Qdrant vector index on **orin-nano** from canonical Git files in both `homelab-iac` and `lab-runner`. This is what powers `rag_search` for semantic lookups across playbooks, docs, and wiki pages.

### Service Deployment via Ansible

Services like the **Raphael AST Mapper** (`deploy_mapper.yml`) and **Raphael TTS** (`deploy_raphael_tts_ubuntu.yml`) are deployed via Ansible playbooks in `homelab-iac/playbooks/`. The mapper runs on **orin-nano** at port **8003** under a dedicated `raphael` system user, installed to `/opt/raphael-mapper` with its own Python venv. The TTS service installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and `onnxruntime-gpu` into `/opt/piper`, deploying a `server.py` that serves speech synthesis via a threaded HTTP server using the `en_US-amy-medium` ONNX voice model.

### Mutating Tool Safety

Tools that change state — `create_tool`, `remember_fact`, `wiki_write`, `restart_service`, `git_sync` — follow a **stage-then-confirm** pattern. They produce a draft or diff and require explicit operator approval before execution, preventing unintended cluster changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:47 AM EST.*
