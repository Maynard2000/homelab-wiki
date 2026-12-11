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
4. **Default** — Falls back to STRATEGY if strategy triggers are found; otherwise CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `cluster_health.py` | Role-aware health check across all nodes |
| `cluster_temps.py` | CPU/GPU temperatures in °C |
| `cluster_uptime.py` | Uptime and 1-min load average |
| `audit_node.py` | Read-only baseline and disk audit per node |
| `check_docker.py` | Docker service status and running containers |
| `inspect_docker.py` | SSH-based Docker inspection on a target node |
| `read_inventory.py` | List all cluster machines, IPs, OS, hardware |
| `hardware_inventory.py` | Hardware specs discovery |
| `discover_nodes.py` | Network node discovery |
| `du_disk_usage.py` | Disk usage reporting |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `git_sync.py` | Stage, commit, tag, and push (non-destructive) |
| `grep_repo.py` | Regex search across repos with context |
| `read_file.py` | Read local text/YAML/Python files |
| `repo_map.py` | Full file list, AST functions, web contracts |
| `code_audit_indexer.py` | Graph-augmented RAG for source patching |
| `scout_and_surgery.py` | Multi-file code surgery |
| `scan_source_directories.py` | Source directory scanning |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search.py` | Vector similarity search over indexed docs |
| `sync_rag.py` | Sync documents to Qdrant (incl. deleted paths) |
| `remember_fact.py` | Persist facts to long-term memory |
| `search_history.py` | Search past conversation history |
| `save_skill.py` | Append validated runbooks to SKILLS.md |

### Wiki Management (`wiki.home`)

| Tool | Purpose |
|------|---------|
| `wiki_read.py` | List or read Markdown pages |
| `wiki_write.py` | Create/update pages and commit to Git |
| `wiki_manage.py` | Move, delete, or trigger Qdrant re-index |
| `wiki_search.py` | Search wiki content |
| `curate_wiki.py` | Wiki curation and maintenance |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search.py` | Public web search for docs/releases |
| `fetch_url.py` | Extract readable text from a URL |
| `vision_analyze.py` | Image analysis via Qwen2.5-VL-7B on agx-orin |

### Service & Deployment

| Tool | Purpose |
|------|---------|
| `restart_service.py` | Restart allowlisted services (requires confirmation) |
| `reset_sandbox.py` | Reset sandbox environment |
| `stage_netboot.py` | Stage network boot configurations |
| `update_topology_cfg.py` | Edit node roles, services, mounts, alert thresholds |
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Locate tools by name/description |

---

## Deployment & Wiring

### Control Plane (`ai-master`)

The FastAPI app (`web.py`) binds to `127.0.0.1` on the configured `raphael_port`. It is deployed by the `deploy_ai_master.yml` Ansible playbook, which installs the systemd unit, virtual environment, and dependencies. The 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) governs tool execution, with a 2-stage stall abort and ticket deduplication for reliability.

### Auxiliary Services

| Service | Host | Port |
|---------|------|------|
| Raphael TTS (Piper) | `thinkpad-p53` | — |
| AST Repo Mapper | `orin-nano` | 8003 |

- **Raphael TTS** — Deployed via `deploy_raphael_tts_ubuntu.yml`. Installs `ffmpeg`, `espeak-ng`, `yt-dlp`, and the Piper voice engine with the `en_US-amy-medium` ONNX model at `/opt/raphael-tts`.
- **AST Repo Mapper** — Deployed via `deploy_mapper.yml` on `orin-nano` at `/opt/raphael-mapper`, port 8003. Runs as a system user `raphael` with a dedicated Python venv. Provides symbol/import/reference graph indexing used by `code_audit_indexer.py`.

### Data Flow

1. User prompt arrives at the FastAPI control plane.
2. `router_triage.py` classifies the tier and selects the backend model.
3. The model generates a tool call (function name + arguments).
4. The harness validates the call against `TOOL SAFETY INVARIANT` (synced with `harness_policy.MUTATING_TOOLS`).
5. The tool's `run()` executes; results are spooled to `/tmp/raphael_out/` and readable via `read_output.py`.
6. `sync_rag.py` keeps Qdrant in sync on every commit, including deleted document paths.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | `repo_map.py` and `code_audit_indexer.py` parse Python ASTs to map

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:45 PM EST.*
