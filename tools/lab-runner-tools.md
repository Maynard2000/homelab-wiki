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
| `read_inventory` | List all known cluster machines, IPs, OS, hardware, RAM, GPUs |

### Discovery & Networking

| Tool | What It Does |
|------|--------------|
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `fetch_url` | Fetch and extract readable plain text from an HTTP/HTTPS URL |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |

### Knowledge & Memory

| Tool | What It Does |
|------|--------------|
| `remember_fact` | Append a bullet point to `MEMORY.md` |
| `save_skill` | Append a validated runbook/workflow to `SKILLS.md` |
| `wiki_read` | List or read a specific Markdown page on `wiki.home` |
| `wiki_search` | Read-only keyword search across wiki pages |
| `web_search` | Search the public web for docs, releases, or troubleshooting |

### Automation & Tooling

| Tool | What It Does |
|------|--------------|
| `git_sync` | Stage, commit, and push changes in an allowed repo |
| `create_tool` | Build a new tool module (only on explicit user request) |

---

## (3) How It Is Deployed and Wired Together

### Orchestrator Architecture

The orchestrator is the central dispatcher. It uses a **4-zone KV cache** to manage context across multi-step tool invocations:

- **Zone 1–3**: Short-term, working, and session context zones that hold recent tool outputs and user intent.
- **Zone 4**: Persistent context for long-lived facts and skill references.

Thread lifecycle management ensures each conversation thread maintains its own cache state, preventing context bleed between independent tasks.

### Context-Aware `create_tool` Gate

The `create_tool` tool is gated behind a context-aware check: it is **only invoked when the user explicitly asks** to create, build, or make a new tool. This prevents accidental tool generation during normal operations.

### Error Handling & Linting

Recent commits hardened the suite with defensive parsing and error recovery:

- **Tool parse/lint errors** are capped at **2 consecutive retries** before the harness aborts, preventing runaway error loops.
- **`_wiki_guard.py`** centralizes all path validation, Markdown linting, and error recovery logic. It enforces a **max 4-column mobile table linter**, ensuring all wiki output remains mobile-friendly.
- Defensive JSON/Markdown parsing catches malformed tool outputs before they propagate.

### Data Flow

1. **User request** arrives at the orchestrator.
2. Orchestrator classifies intent and selects the appropriate tool.
3. Tool executes via `run(**kwargs)`, typically SSH-ing into cluster nodes or reading local files.
4. Results are cached in the orchestrator's KV zones and returned to the user.
5. For wiki output, `_wiki_guard.py` validates formatting before publishing.

### Inventory Management

`inventory.json` is the single source of truth for cluster node data. It is updated by `discover_nodes` and read by most inspection tools. `inventory.md` is a human-readable mirror generated from the same data.

### Git Integration

`git_sync` handles version control for allowed repositories (`raphael` and `homelab-iac`), enabling automated commits of configuration changes, inventory updates, and wiki edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:41 AM EST.*
