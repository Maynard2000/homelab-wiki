# Lab Runner Tool Suite

## Overview

The **Lab Runner** is a Python-based automation toolkit deployed at `~/lab-runner/` on the control-plane machine. It provides a collection of modular tools that allow the AI assistant (Raphael) to inspect, monitor, and manage the homelab cluster programmatically. Each tool is a self-contained Python module exposing a standard interface: a `TOOL_NAME` string, a `TOOL_DESC` string, and a `run(**kwargs)` entry point. A central **orchestrator** classifies incoming requests, manages thread lifecycle, and dispatches them to the correct tool via a context-aware `create_tool` gate.

---

## (1) What Is Installed and Configured

The suite lives as a directory tree under `~/lab-runner/`:

| Path | Purpose |
|------|---------|
| `~/lab-runner/` | Root directory for the entire tool suite |
| `~/lab-runner/tools/` | All individual tool modules |
| `~/lab-runner/inventory.json` | Machine-readable cluster inventory |
| `~/lab-runner/inventory.md` | Human-readable Markdown inventory |
| `~/lab-runner/config.py` | Runner configuration |
| `~/lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting & error recovery |

The orchestrator now implements a **4-zone KV cache architecture** with thread lifecycle management, ensuring efficient context handling across multi-step tool invocations.

---

## (2) Available Tools

### Cluster & Node Inspection

| Tool | What It Does |
|------|--------------|
| `audit_node` | Safe read-only baseline and disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU and GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `read_inventory` | Lists all known machines, IPs, OS, hardware, RAM, GPUs |

### Documentation & Knowledge

| Tool | What It Does |
|------|--------------|
| `wiki_read` | List or read Markdown pages on wiki.home |
| `wiki_search` | Read-only keyword search across wiki pages |
| `remember_fact` | Appends a bullet to `MEMORY.md` |
| `save_skill` | Appends a validated runbook to `SKILLS.md` |

### External & Utility

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetches and extracts plain text from an HTTP/HTTPS URL |
| `web_search` | Searches the public web for docs, releases, troubleshooting |
| `git_sync` | Stage, commit, and push changes in allowed repos |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |
| `create_tool` | Build a new tool (gated—only on explicit user request) |

---

## (3) How It Is Wired Together

### Orchestrator & Thread Lifecycle

The orchestrator sits at the top of the call chain. Recent architecture (commit `350d283`) introduces:

- **4-Zone KV Cache** — Context is partitioned into four zones (system prompt, inventory state, conversation history, tool results) to manage token budget efficiently.
- **Thread Lifecycle** — Each user request spawns a thread that tracks state through classification → routing → execution → response.
- **Context-Aware `create_tool` Gate** — The `create_tool` tool is only unlocked when the orchestrator detects an explicit user intent to build something new, preventing accidental tool generation.

### Error Handling & Guard Rails

- **Tool Parse/Lint Cap** (commit `44e802c`): Consecutive tool parse or lint errors are capped at **2 retries** before the orchestrator aborts and surfaces the failure. This prevents runaway loops on malformed tool output.
- **`_wiki_guard.py`** (commits `5c1e1ca`, `e81bcd5`, `c1c32d0`): Centralizes all path validation, Markdown linting, and error recovery. Enforces a **max 4-column mobile table** rule and provides defensive JSON/Markdown parsing with graceful fallback.

### Data Flow

1. **User request** arrives at the orchestrator.
2. Orchestrator classifies intent and selects the appropriate tool.
3. Tool executes via `run(**kwargs)`, reading from `inventory.json` or live nodes as needed.
4. Results flow back through the orchestrator's KV cache zones.
5. If the tool produces wiki content, `_wiki_guard.py` validates formatting before output.

### Inventory Management

`discover_nodes` performs LAN scans, detects OS/init system/hardware/RAM/GPU/Docker status, and writes both `inventory.json` (machine-readable) and `inventory.md` (human-readable). All cluster-facing tools (`cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, `audit_node`) read from this inventory to know which nodes to target.

### Git Sync

`git_sync` keeps the wiki and documentation repositories (`raphael` or `homelab-iac`) in sync with remote, staging and committing changes automatically after wiki generation or manual edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:35 AM EST.*
