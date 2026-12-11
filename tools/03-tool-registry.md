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
2. **Keyword triggers** — Strategy keywords (`architect`, `refactor`, `ansible`, `systemd`, etc.) and tool keywords (`health`, `deploy`, `git`, `gpu`, etc.) force the tier.
3. **Short-prompt heuristic** — ≤ 4 words with no known target → CHAT.
4. **LLM fallback** — A 2.5-second call to `qwen2.5-3b-instruct` at `ROUTER_URL` classifies the prompt; default is CODE.

---

## Tool Categories

### Infrastructure & Cluster Monitoring

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only OS/disk audit on a target node |
| `check_docker` | Docker status + running containers across cluster |
| `cluster_health` | Role-aware health check across all nodes |
| `cluster_temps` | CPU/GPU temperatures across cluster |
| `cluster_uptime` | Uptime and load average across nodes |
| `read_inventory` | List all cluster machines, IPs, OS, hardware |
| `hardware_inventory` | Hardware specs discovery |
| `discover_nodes` | Auto-discover new cluster nodes |
| `inspect_docker` | Read-only Docker inspection on a specific node |
| `du_disk_usage` | Disk usage analysis |

### Code & Repository Operations

| Tool | Purpose |
|------|---------|
| `code_audit_indexer` | Graph-augmented RAG indexing for source files |
| `git_sync` | Stage, commit, tag, and push (non-destructive) |
| `grep_repo` | Regex search across homelab-iac or lab-runner |
| `read_file` | Read local text/Markdown/YAML/Python files |
| `repo_map` | Full file list, AST functions, web contracts |
| `scout_and_surgery` | Multi-file code surgery |
| `restart_service` | Restart allowlisted services (e.g. `raphael-web`) |

### Knowledge & RAG

| Tool | Purpose |
|------|---------|
| `rag_search` | Retrieve from Qdrant vector store |
| `sync_rag` | Re-index documents into Qdrant |
| `remember_fact` | Persist a fact to long-term memory |
| `search_history` | Search past conversation/tool history |
| `save_skill` | Append validated runbooks to SKILLS.md |

### Wiki Management

| Tool | Purpose |
|------|---------|
| `wiki_read` | List or read Markdown pages on wiki.home |
| `wiki_write` | Create/update a page and commit to Git |
| `wiki_manage` | Move, delete, or trigger Qdrant re-index |
| `wiki_search` | Search wiki content |
| `curate_wiki` | Automated wiki curation |

### Web & Vision

| Tool | Purpose |
|------|---------|
| `web_search` | Public web search for docs/releases |
| `fetch_url` | Extract readable text from an HTTP URL |
| `vision_analyze` | Image analysis via Qwen2.5-VL-7B on agx-orin |

### Output & Spool

| Tool | Purpose |
|------|---------|
| `read_output` | Read line ranges from `/tmp/raphael_out/` logs |
| `search_output` | Search spooled command output |

### Topology & Netboot

| Tool | Purpose |
|------|---------|
| `update_topology_cfg` | Edit node roles, services, mounts, alert thresholds |
| `stage_netboot` | Stage PXE netboot images for provisioning |

---

## Deployment & Wiring

The tool registry is deployed via the `ai-master.yml` Ansible playbook which:

1. Creates the `ctrl_user` account and `~/lab-runner/` directory.
2. Sets up a Python venv and installs dependencies.
3. Writes the `raphael.service` systemd unit (user-level, bound to `127.0.0.1`).
4. Disables retired services (Hermes, SkillClaw).

The harness uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in recent refactoring. A **TOOL SAFETY INVARIANT** synced with `harness_policy.MUTATING_TOOLS` ensures destructive tools require explicit confirmation. The watchdog implements a 2-stage stall abort with ticket deduplication and secret redaction.

Supporting services deployed alongside the registry:

- **Raphael Mapper** (`deploy_mapper.yml`) — AST repo & web contract mapper on `orin-nano`, port 8003, running as a system service under user `raphael`.
- **Raphael TTS** (`deploy_raphael_tts_ubuntu.yml`) — Piper-based text-to-speech on Ubuntu compute nodes using `en_US-amy-medium` voice model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **AST** | Abstract Syntax Tree | `repo_map` and `code_audit_indexer` parse Python ASTs to find functions, routes, and imports without executing code |
| **RAG** | Retrieval-Augmented Generation | `rag_search` and `sync_rag` let Raphael pull relevant context from Qdrant before answering, grounding responses in homelab docs |
| **PXE** | Preboot Execution Environment | `stage_netboot` prepares PXE boot images so new nodes can be provisioned over the network |
| **TTS** | Text-to-Speech | The Raphael TTS service converts text responses to audio via Piper on compute nodes |
| **PXE** | Preboot eXecution Environment | Network-boot protocol used by `stage_netboot` for bare-metal provisioning |
| **YAML** | YAML Ain't Markup Language | All Ansible playbooks and configs use YAML; many tools parse it |
| **LLM** | Large Language Model | The 3B fallback model in `router_triage.py` classifies ambiguous prompts |
| **API** | Application Programming

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:55 PM EST.*
