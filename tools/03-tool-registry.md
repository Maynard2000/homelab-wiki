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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) fire immediately.
3. **Short-prompt heuristic** — ≤ 4 words with no known target → CHAT.
4. **3B model fallback** — Ambiguous prompts hit `qwen2.5-3b-instruct` at `ROUTER_URL/chat/completions` with a 2.5 s timeout and `max_tokens: 6`.
5. **Default** — Falls back to STRATEGY if strategy keywords match, otherwise CODE.

---

## Complete Tool Table

### Cluster Monitoring & Audit

| Tool | Signature | Purpose |
|------|-----------|---------|
| `cluster_health.py` | `run()` | Role-aware health check across all nodes |
| `cluster_temps.py` | `run()` | CPU/GPU temps (°C) across cluster |
| `cluster_uptime.py` | `run()` | Uptime + 1-min load average |
| `check_docker.py` | `run()` | Docker service status + running containers |
| `audit_node.py` | `run(hostname)` | Read-only baseline/disk audit on target node |
| `discover_nodes.py` | `run()` | LAN scan to discover SSH-accessible nodes |
| `hardware_inventory.py` | `run(node, refresh)` | Saved or live-probed hardware specs |
| `read_inventory.py` | `run()` | List all nodes, IPs, OS, RAM, GPUs |
| `du_disk_usage.py` | `run(path, top, min_mb, hostname)` | Sorted disk usage per directory on each node |

### Code & Repository Operations

| Tool | Signature | Purpose |
|------|-----------|---------|
| `read_file.py` | `run(path)` | Read local text/YAML/Python files |
| `grep_repo.py` | `run(repo, pattern, glob, context)` | Regex search across repos |
| `repo_map.py` | `run(repo)` | Full file list, AST functions, config keys |
| `git_sync.py` | `run(repo, message)` | Stage, commit, tag, and push changes |
| `scout_and_surgery.py` | `run(repo, task)` | Multi-file patch drafting via 14B→32B pipeline |
| `create_tool.py` | `run(tool_name, spec)` | Draft a new tool for operator approval |
| `restart_service.py` | `run(service, confirmed)` | Restart allowlisted service after patches |

### Knowledge & Memory

| Tool | Signature | Purpose |
|------|-----------|---------|
| `rag_search.py` | `run(query)` | Semantic vector search via Qdrant on orin-nano |
| `sync_rag.py` | `run(reset)` | Rebuild or incrementally update Qdrant index |
| `search_history.py` | `run(query, limit)` | Search past chat threads for decisions |
| `remember_fact.py` | `run(fact, confidence, evidence)` | Stage behavioral inference for approval |
| `save_skill.py` | `run(title, steps)` | Append validated runbook to SKILLS.md |

### Wiki (OtterWiki / wiki.home)

| Tool | Signature | Purpose |
|------|-----------|---------|
| `wiki_read.py` | `run(page)` | List or read Markdown pages |
| `wiki_write.py` | `run(page, content)` | Create/update page and commit to Git |
| `wiki_search.py` | `run(keyword)` | Keyword search across all `.md` pages |
| `wiki_manage.py` | `run(action, src, dst)` | Move, delete, or trigger RAG re-index |
| `curate_wiki.py` | `run(**kwargs)` | Wiki curation operations |

### Web & Vision

| Tool | Signature | Purpose |
|------|-----------|---------|
| `web_search.py` | `run(query)` | Public web search for docs/releases |
| `fetch_url.py` | `run(url)` | Extract readable text from a URL |
| `vision_analyze.py` | `run(image_path, question)` | Image analysis via Qwen2.5-VL-7B on agx-orin |

### Topology & Provisioning

| Tool | Signature | Purpose |
|------|-----------|---------|
| `update_topology_cfg.py` | `run(node, role_badge, …)` | Edit node services, mounts, alert thresholds |
| `stage_netboot.py` | `run(**kwargs)` | Stage netboot provisioning actions |

---

## Deployment & Wiring

The entire stack deploys via Ansible from `homelab-iac`:

- **`ai-master.yml`** — Creates the `~/lab-runner` directory, installs the Python venv, writes the `raphael.service` systemd unit, and enables it. The FastAPI app binds to `127.0.0.1` on `raphael_port` (localhost only — external access is proxied).
- **`deploy_raphael_tts_ubuntu.yml`** — Provisions TTS (Piper) with `onnxruntime-gpu`, `espeak-ng`, and voice models under a dedicated `piper_dir` with its own venv.
- **`migrate-raphael-voice.yml`** — Exports voice config (`raphael.onnx.json`) for TTS migration.

Tool invocations flow: **User prompt → `router_triage.py` tier classification → tier model (3B/14B/32B) → tool `run()` dispatch → result returned to user**. The recent commit `350d283` added a 4-zone KV cache architecture and a context-aware `create_tool` gate, while `44e802c` caps consecutive tool parse/lint errors at 2 retries to prevent runaway loops.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:33 AM EST.*
