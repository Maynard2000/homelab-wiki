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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force their respective tiers.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5-second timeout and `max_tokens: 6`. The model returns a single word: CHAT, CODE, or STRATEGY.
4. **Default** — Falls back to CODE if the LLM call fails.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node.py` | Read-only baseline + disk audit on a target node |
| `check_docker.py` | Docker service status + running containers on all nodes |
| `cluster_health.py` | Role-aware health check across all nodes |
| `cluster_temps.py` | CPU/GPU temperatures across cluster |
| `cluster_uptime.py` | Uptime + 1-min load average across nodes |
| `read_inventory.py` | List all cluster machines, IPs, OS, hardware from `inventory.json` |
| `discover_nodes.py` | Discover new nodes on the network |
| `hardware_inventory.py` | Hardware specs (RAM, DIMM, motherboard) |
| `inspect_docker.py` | Read-only Docker inspection over SSH on a target node |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer.py` | Graph-augmented RAG: index a source file with symbol/import/reference graph |
| `grep_repo.py` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `read_file.py` | Read a local text/Markdown/YAML/Python file |
| `repo_map.py` | Full file list, AST functions/routes, web contracts, config keys |
| `git_sync.py` | Non-destructively stage, commit, tag, and push changes |
| `scout_and_surgery.py` | Multi-file code surgery workflow |
| `scan_source_directories.py` | Scan source directories for analysis |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search.py` | Search the RAG vector store for relevant knowledge |
| `remember_fact.py` | Persist a fact to long-term memory |
| `search_history.py` | Search conversation/command history |
| `save_skill.py` | Append a validated runbook to `SKILLS.md` |
| `sync_rag.py` | Sync documents (including OtterWiki) to Qdrant vector DB |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read.py` | List or read Markdown pages in `wiki.home` |
| `wiki_write.py` | Create/update a page and commit to Git |
| `wiki_search.py` | Search wiki pages |
| `wiki_manage.py` | Move/rename/delete pages or trigger Qdrant re-index |
| `curate_wiki.py` | Curate and organize wiki content |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search.py` | Search the public web for docs, releases, troubleshooting |
| `fetch_url.py` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `vision_analyze.py` | Analyze images via Qwen2.5-VL-7B on `agx-orin` |

### Operations & Safety

| Tool | Purpose |
|------|---------|
| `restart_service.py` | Restart allowlisted service (`raphael-web`) with confirmation |
| `reset_sandbox.py` | Reset the sandbox environment |
| `stage_netboot.py` | Stage network boot configurations |
| `update_topology_cfg.py` | Track node services, mounts, alert thresholds on topology |
| `du_disk_usage.py` | Disk usage analysis |
| `read_output.py` | Read spooled command logs from `/tmp/raphael_out/` |
| `search_output.py` | Search spooled output logs |
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Look up tools by name or capability |

---

## Deployment & Wiring

The tool registry is deployed through Ansible playbooks that manage each service's lifecycle:

- **`ai-master.yml`** — Deploys the FastAPI control plane (`raphael.service`) on `ai-master`. Creates the systemd unit, virtual environment, and ensures retired services are stopped.
- **`deploy_mapper.yml`** — Deploys the AST Repo & Web Contract Mapper (`raphael-mapper.service`) on `orin-nano` at port `8003`, running as a dedicated system user `raphael` with `/usr/sbin/nologin`.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline (Piper voice engine with `en_US-amy-medium` model) on `thinkpad-p53` at `/opt/raphael-tts`, installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and Python dependencies.

All tools are invoked through the 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in recent refactoring. The harness enforces a `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`, ensuring destructive operations require explicit confirmation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **AST** | Abstract Syntax Tree | `repo_map.py` and `code_audit_indexer.py` parse Python ASTs to map functions, routes, and imports without executing code |
| **RAG** | Retrieval-Augmented Generation | `rag_search.py` and `sync_rag.py` let Raphael query a vector DB (Qdrant) for relevant context before answering |
| **TTS** | Text-to-Speech | `deploy_raphael_t

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:09 AM EST.*
