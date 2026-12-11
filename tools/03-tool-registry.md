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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force a tier.
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5-second timeout and `max_tokens: 6` to classify it.
4. **Default** — Falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker` | Docker service status + running containers across cluster |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures in °C across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `read_inventory` | List all cluster machines, IPs, OS, hardware from `inventory.json` |
| `hardware_inventory` | Hardware spec discovery |
| `discover_nodes` | Discover new nodes on the network |
| `inspect_docker` | Read-only Docker inspection over SSH on a target node |
| `du_disk_usage` | Disk usage reporting |
| `update_topology_cfg` | Track/add/remove node services, mounts, alert thresholds |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | Graph-augmented RAG indexing of source files for patching |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `repo_map` | Full file list, AST functions/routes, config keys of a repo |
| `git_sync` | Non-destructive stage, commit, tag, and push |
| `read_file` | Read a local text/Markdown/YAML/Python file |
| `read_output` | Read line ranges from spooled logs in `/tmp/raphael_out/` |
| `search_output` | Search spooled command output |
| `scout_and_surgery` | Multi-file code surgery workflow |
| `scan_source_directories` | Scan source trees for patterns |
| `create_tool` | Scaffold a new tool module |

### Knowledge & Wiki Management

| Tool | Purpose |
|------|---------|
| `rag_search` | Semantic vector search across playbooks/docs/OtterWiki via Qdrant on `orin-nano` |
| `sync_rag` | Trigger Qdrant RAG re-index |
| `wiki_read` | List or read Markdown pages on wiki.home |
| `wiki_write` | Create/update a Markdown page and commit to Git |
| `wiki_search` | Search wiki pages |
| `wiki_manage` | Move/rename/delete wiki pages or trigger re-index |
| `curate_wiki` | On-demand subject discovery and wiki curation with TLA Learning Corner |
| `remember_fact` | Persist a fact for future recall |
| `save_skill` | Append a validated runbook to `SKILLS.md` |
| `search_history` | Search past conversation/tool history |

### Web & External

| Tool | Purpose |
|------|---------|
| `web_search` | Public web search for docs, releases, troubleshooting |
| `fetch_url` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on `agx-orin` |

### Service & System Control

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart allowlisted services (e.g., `raphael-web`) after confirmation |
| `reset_sandbox` | Reset the sandbox environment |
| `stage_netboot` | Stage network boot configurations |

---

## Deployment & Wiring

The entire tool registry is deployed via the `ai-master.yml` Ansible playbook:

- **Service unit**: `raphael.service` (user-level systemd, `scope: user`)
- **Runtime**: `uvicorn` serving `web:app` on `127.0.0.1:{{ raphael_port }}`
- **Virtual environment**: `{{ runner_dir }}/.venv/`
- **User**: `ctrl_user` with `XDG_RUNTIME_DIR=/run/user/1000`
- **Restart policy**: `Restart=always`, `RestartSec=3`
- **Boot**: Enabled via `default.target`

The TTS (text-to-speech) subsystem is deployed separately via `deploy_raphael_tts_ubuntu.yml`, which installs `espeak-ng`, `yt-dlp`, and Piper TTS with GPU-accelerated ONNX runtime (`onnxruntime-gpu`) in its own virtualenv under `{{ piper_dir }}/venv`. Voice models are stored in `{{ piper_dir }}/voices/` and configuration is exported as `raphael.onnx.json`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters |
|------|---------|----------------|
| **AST** | Abstract Syntax Tree | `repo_map` parses Python ASTs to map functions/routes without executing code |
| **RAG** | Retrieval-Augmented Generation | `rag_search` and `code_audit_indexer` use vector search to ground LLM answers in real repo data |
| **TTS** | Text-to-Speech | Piper TTS gives Raphael a voice; deployed via dedicated Ansible playbook |
| **STT** | Speech-to-Text | Complements TTS for voice interaction pipelines |
| **KV-cache** | Key-Value Cache | Caches attention keys/values during LLM inference to speed up multi-turn conversations |
| **MoE** | Mixture of Experts | Architecture pattern where only a subset of model parameters activate per token, enabling larger models with lower compute |
| **OOM** | Out of Memory | Critical failure mode when GPU/R

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:40 PM EST.*
