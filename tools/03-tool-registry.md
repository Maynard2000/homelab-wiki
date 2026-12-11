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
3. **LLM fallback** — Short ambiguous prompts are sent to `qwen2.5-3b-instruct` with a 2.5-second timeout and `max_tokens: 6` for classification.
4. **Default** — If the LLM call fails or times out, the prompt defaults to CODE (or STRATEGY if strategy keywords are present).

---

## Tool Scoping & Latency Optimisation

Recent commits (`b841af6`, `885434c`) introduced **tier-aware static/lean tool scoping** to reduce prefill latency and unified RAM pressure on memory-constrained nodes:

- **`agx-orin`** (32B, 64K context): uses a **static full tool prefix** — all tools are injected into the system prompt. The `active_ctx_limit` was synced to 32768 tokens (`b28c9f1`).
- **8K-context nodes** (e.g., `z170n`): use **lean `core_ro` scoping** — only a minimal subset of read-only tools is injected, keeping the prompt short enough to fit within the smaller context window.
- **`find_tool`** (`2c1e1fb`): a meta-tool added to `capability_gate` base scoping so that even lean-scoped nodes can discover and invoke tools not in their default prefix.

This two-tier scoping strategy means the model never sees more tools than its context budget can handle, reducing time-to-first-token and avoiding OOM conditions on smaller nodes.

---

## Complete Tool Table

Tools are grouped by domain. Each exposes a `run()` function callable by the Raphael control plane.

### Infrastructure & Cluster Monitoring

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `audit_node.py` | `audit_node` | Read-only baseline/disk audit on a target node |
| `check_docker.py` | `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health.py` | `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_temps.py` | `cluster_temps` | CPU/GPU temperatures (°C) across all nodes |
| `cluster_uptime.py` | `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `discover_nodes.py` | `discover_nodes` | Discover and enumerate cluster nodes |
| `hardware_inventory.py` | `hardware_inventory` | Hardware specs (RAM, DIMM, motherboard, GPU) |
| `inspect_docker.py` | `inspect_docker` | Read-only Docker inspection over SSH on a target node |
| `read_inventory.py` | `read_inventory` | List all cluster machines, IPs, OS, hardware from inventory.json |
| `du_disk_usage.py` | `du_disk_usage` | Disk usage reporting |
| `update_topology_cfg.py` | `update_topology_cfg` | Track/add/remove node services, mounts, alert thresholds |

### Code & Repository Operations

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `code_audit_indexer.py` | `code_audit_indexer` | Graph-augmented RAG audit of a source file with ranked snippets |
| `git_sync.py` | `git_sync` | Non-destructive stage/commit/push for raphael or homelab-iac |
| `grep_repo.py` | `grep_repo` | Regex search across repos with context lines |
| `read_file.py` | `read_file` | Read a local text/Markdown/YAML/Python file |
| `repo_map.py` | `repo_map` | Full file list, AST functions/routes, config keys of a repo |
| `scout_and_surgery.py` | `scout_and_surgery` | Multi-file code surgery workflow |
| `scan_source_directories.py` | `scan_source_directories` | Scan source directories for analysis |
| `restart_service.py` | `restart_service` | Restart allowlisted service (e.g., `raphael-web`) after patches |

### Knowledge & Search

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `rag_search.py` | `rag_search` | Semantic vector search across playbooks/docs/OtterWiki via Qdrant |
| `sync_rag.py` | `sync_rag` | Trigger RAG re-indexing |
| `web_search.py` | `web_search` | Public web search for docs, releases, troubleshooting |
| `fetch_url.py` | `fetch_url` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `search_history.py` | `search_history` | Search conversation/command history |
| `remember_fact.py` | `remember_fact` | Persist a fact for future recall |

### Wiki Management

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `wiki_read.py` | `wiki_read` | List or read Markdown pages in wiki.home |
| `wiki_write.py` | `wiki_write` | Create/update a Markdown page and commit to Git |
| `wiki_manage.py` | `wiki_manage` | Move/rename/delete pages or trigger Qdrant re-index |
| `wiki_search.py` | `wiki_search` | Search wiki pages |
| `curate_wiki.py` | `curate_wiki` | Curate and organise wiki content |

### Output & Spooled Logs

| Tool File | `TOOL_NAME` | Description |
|-----------|-------------|-------------|
| `read_output.py` | `read_output` | Read a line range from spooled logs in `/tmp/raphael_out/` |
| `search_output.py` | `search_output` | Search spooled command output |

### Meta & Lifecycle

| Tool File | `TOOL_NAME` | Description |
|-----------|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:06 PM EST.*
