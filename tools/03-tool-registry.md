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
3. **LLM fallback** — If no keyword matches, the prompt is sent to `qwen2.5-3b-instruct` via the router endpoint with a 2.5 s timeout and `max_tokens: 6`. The model returns a single tier word.
4. **Default** — On timeout or failure, falls back to STRATEGY if strategy keywords exist, otherwise CODE.

---

## Tool Catalogue

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures across cluster |
| `cluster_uptime` | Uptime and 1-min load average across nodes |
| `discover_nodes` | LAN scan to discover SSH-accessible nodes, refresh inventory |
| `du_disk_usage` | Sorted disk usage per directory on each node |
| `hardware_inventory` | Read or re-probe hardware specs (RAM, GPU, NICs, SSD) |
| `inspect_docker` | Read-only Docker inspection on a specific node |
| `read_inventory` | List all cluster machines, IPs, OS, hardware from inventory.json |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | AST-index a source file, return ranked snippets/call-sites |
| `grep_repo` | Regex search across `~/homelab-iac` or `~/lab-runner` |
| `read_file` | Read a local text/Markdown/YAML/Python file |
| `repo_map` | Full file list, AST functions/routes, config keys of a repo |
| `scout_and_surgery` | Map repo → scout targets → draft multi-file patches |
| `git_sync` | Stage, commit, tag, and push in raphael or homelab-iac |
| `create_tool` | Draft a new tool and stage it for approval |

### Knowledge & Memory

| Tool | Purpose |
|------|---------|
| `rag_search` | Semantic vector search across playbooks/docs in Qdrant |
| `sync_rag` | Rebuild or incrementally update the Qdrant RAG index |
| `search_history` | Search past chat threads for prior decisions/topics |
| `remember_fact` | Stage a learned inference into profile_user.yaml |
| `save_skill` | Append a validated runbook to SKILLS.md |
| `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_write` | Create/update a wiki page and commit to Git |
| `wiki_search` | Keyword search across all .md pages in OtterWiki |
| `wiki_manage` | Move/rename/delete wiki pages or trigger re-index |

### Output & Spooled Logs

| Tool | Purpose |
|------|---------|
| `read_output` | Read a line range from `/tmp/raphael_out/` |
| `search_output` | Search a spooled log for a specific symbol/error |

### Web & Vision

| Tool | Purpose |
|------|---------|
| `fetch_url` | Fetch readable plain text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs/releases/troubleshooting |
| `vision_analyze` | Analyze images via Qwen2.5-VL-7B on agx-orin |

### Service & Topology Management

| Tool | Purpose |
|------|---------|
| `restart_service` | Restart allowlisted service (`raphael-web`) after patches |
| `update_topology_cfg` | Track node services, mounts, alert thresholds |
| `reset_sandbox` | Reset sandbox environment |
| `stage_netboot` | Stage netboot configuration |
| `scan_source_directories` | Scan source directories for audit |

---

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Role |
|----------|------|
| `ai-master.yml` | Deploys `raphael.service`, disables Hermes/SkillClaw |
| `deploy_raphael_tts_ubuntu.yml` | Installs TTS stack (Piper, espeak-ng, yt-dlp) |
| `migrate-raphael-voice.yml` | Migrates voice model config to ONNX export |

### Data Flow

1. User prompt arrives at the FastAPI app (`web:app`) on `127.0.0.1:{{ raphael_port }}`.
2. `router_triage.py` classifies the tier (CHAT/CODE/STRATEGY).
3. The appropriate backend model (3B local, 14B on z170n, or 32B on agx-orin) processes the prompt and may invoke tools.
4. Tools execute via SSH to cluster nodes, local file I/O, or HTTP calls to Qdrant/wiki services.
5. Spooled outputs land in `/tmp/raphael_out/` for large results, readable via `read_output`/`search_output`.
6. Git commits are pushed via `git_sync`; wiki changes commit to the OtterWiki repo on sandbox.

### Recent Changes (from commits)

- `grep_repo.py` gained cross-repo zero-match fallback and repo tags.
- `max_tokens` is now clamped dynamically for 8K context windows.
- Multi-hop tool loops are gated to spool tools only.
- KV-cache system prefix is preserved; rolling summary syncs and compaction runs async.
- `n_ctx=active_ctx_limit` is passed to `parse_llama_telemetry`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:26 PM EST.*
