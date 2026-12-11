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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the tier without an LLM call.
3. **Short-prompt heuristic** — Prompts ≤ 4 words with no known target names default to CHAT.
4. **LLM fallback** — A 2.5-second-timeout call to `qwen2.5-3b-instruct` via `ROUTER_URL` classifies the prompt. If the LLM call fails, the system falls back to keyword matching and defaults to CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node.py` | Read-only OS/package/disk baseline on a target node |
| `check_docker.py` | Docker service status + running containers across all nodes |
| `cluster_health.py` | Role-aware health check across all cluster nodes |
| `cluster_temps.py` | CPU/GPU temperatures in °C across all nodes |
| `cluster_uptime.py` | Uptime and 1-minute load average across all nodes |
| `read_inventory.py` | List all known machines, IPs, OS, hardware, RAM, GPUs |
| `hardware_inventory.py` | Hardware spec discovery |
| `discover_nodes.py` | Network node discovery |
| `inspect_docker.py` | Read-only Docker inspection on a specific node via SSH |
| `du_disk_usage.py` | Disk usage analysis |
| `update_topology_cfg.py` | Track node services, mounts, alert thresholds |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer.py` | Graph-augmented RAG indexing of source files for patching |
| `git_sync.py` | Non-destructive stage/commit/push to raphael or homelab-iac |
| `grep_repo.py` | Regex search across repos with context lines |
| `read_file.py` | Read local text/Markdown/YAML/Python files |
| `repo_map.py` | Full file list, AST functions/routes, config keys of a repo |
| `scout_and_surgery.py` | Multi-file code surgery workflow |
| `scan_source_directories.py` | Scan source directories for analysis |
| `restart_service.py` | Restart allowlisted services (e.g., `raphael-web`) |
| `create_tool.py` | Scaffold a new tool module |
| `find_tool.py` | Search the tool registry |

### Knowledge & RAG

| Tool | Purpose |
|------|---------|
| `rag_search.py` | Retrieval-Augmented Generation search over indexed docs/lessons |
| `sync_rag.py` | Sync and re-index RAG knowledge base |
| `remember_fact.py` | Persist a fact to long-term memory |
| `search_history.py` | Search past conversation/tool history |
| `save_skill.py` | Append a validated runbook to SKILLS.md |
| `wiki_read.py` | List or read Markdown pages on wiki.home |
| `wiki_write.py` | Create/update a wiki page and commit to Git |
| `wiki_manage.py` | Move/rename/delete wiki pages or trigger Qdrant re-index |
| `wiki_search.py` | Search wiki content |
| `curate_wiki.py` | Wiki curation and maintenance |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search.py` | Public web search for docs, releases, troubleshooting |
| `fetch_url.py` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `vision_analyze.py` | Analyze images via Qwen2.5-VL-7B on agx-orin |

### Output & Spool

| Tool | Purpose |
|------|---------|
| `read_output.py` | Read line ranges from spooled logs in `/tmp/raphael_out/` |
| `search_output.py` | Search spooled command output |

---

## Deployment & Wiring

The entire stack is deployed via the `ai-master.yml` Ansible playbook:

- **Service unit**: `raphael.service` (user-scoped systemd) runs `uvicorn web:app` bound to `127.0.0.1` on `{{ raphael_port }}`.
- **Virtual environment**: `{{ runner_dir }}/.venv` holds all Python dependencies.
- **Working directory**: `{{ runner_dir }}` (i.e., `~/lab-runner`).
- **Restart policy**: `Restart=always`, `RestartSec=3` — the service self-heals on crash.
- **Retired services**: Hermes and SkillClaw are explicitly disabled/stopped to prevent port conflicts or resource waste.

The TTS (text-to-speech) subsystem is deployed separately via `deploy_raphael_tts_ubuntu.yml`, which installs `espeak-ng`, `yt-dlp`, and Piper TTS with `onnxruntime-gpu` in its own virtualenv under `{{ piper_dir }}`. Voice models are exported as ONNX (`.onnx.json`) via `migrate-raphael-voice.yml`.

Recent commits show active development on `rag_search.py`: it now fast-paths OOM, incident, and lesson queries directly to RAG, prepends matching `docs/LESSONS.md` entries, and keeps results inline when verified lessons match — reducing round-trips for common operational questions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **RAG** | Retrieval-Augmented Generation | `rag_search.py` retrieves relevant docs/lessons before the LLM generates an answer, grounding responses in real homelab data |
| **AST** | Abstract Syntax Tree | `repo_map.py` parses Python ASTs to map functions/routes without executing code |
| **OOM** | Out of Memory | Fast-pathed to RAG so Raphael can instantly surface past OOM incident resolutions |
| **TTS** | Text-to-Speech | Piper TTS with ON

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:14 PM EST.*
