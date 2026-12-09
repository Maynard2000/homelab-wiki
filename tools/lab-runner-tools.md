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

The orchestrator implements a **4-zone KV cache architecture** with thread lifecycle management, ensuring efficient context handling across multi-step tool invocations. The `create_tool` gate is context-aware: it only fires when the user explicitly asks to create, build, or make a new tool. The harness caps consecutive tool parse/lint errors at **2 retries** before aborting, preventing runaway loops.

---

## (2) Available Tools

### Cluster & Node Inspection

| Tool | What It Does |
|------|--------------|
| `audit_node` | Safe read-only baseline and disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast read-only health check across all discovered nodes |
| `cluster_temps` | CPU and GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `read_inventory` | List all known machines, IPs, OS, hardware, RAM, GPUs |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |

### Knowledge & Memory

| Tool | What It Does |
|------|--------------|
| `remember_fact` | Appends a bullet point to `MEMORY.md` |
| `save_skill` | Appends a validated runbook/workflow to `SKILLS.md` |
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_search` | Read-only keyword search across wiki pages |

### External & Deployment

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetch and extract plain text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |
| `git_sync` | Stage, commit, and push in `raphael` or `homelab-iac` repos |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |
| `create_tool` | Only fires on explicit user request to build a new tool |

---

## (3) How It Is Deployed and Wired Together

### Orchestrator & Thread Lifecycle

The orchestrator sits between the user (or AI assistant) and the tool modules. It uses a **4-zone KV cache** to maintain context across multi-step interactions—storing recent tool outputs, intermediate state, and conversation history in separate cache zones to avoid context overflow. Thread lifecycle management ensures that each conversation thread is properly initialized, maintained, and torn down.

### Context-Aware `create_tool` Gate

The `create_tool` tool is gated behind a context-aware check. It will **only** activate when the user explicitly uses language like "create," "build," or "make" a new tool. This prevents accidental tool scaffolding during normal operations.

### Error Handling & Retry Cap

The harness enforces a **2-retry cap** on consecutive tool parse or lint errors. If a tool invocation fails to parse its output or fails Markdown linting twice in a row, the harness aborts the chain rather than entering a runaway retry loop. This is complemented by `_wiki_guard.py`, which centralizes:

- Path validation and Markdown linting
- Defensive JSON/Markdown parsing
- Error recovery logic

### Inventory Data Flow

1. `discover_nodes` scans the LAN via SSH, detecting OS, init system, hardware, RAM, GPU, and Docker status.
2. Results are written to `inventory.json` (machine-readable) and `inventory.md` (human-readable).
3. All other cluster tools (`cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, `audit_node`) read from `inventory.json` to determine target nodes.

### Git Sync & Wiki Integration

- `git_sync` pushes changes to the `raphael` or `homelab-iac` repositories.
- `wiki_read` and `wiki_search` interface with `http://wiki.home` for documentation access.
- `_wiki_guard` enforces a max 4-column mobile table linter and centralized path/Markdown validation on all wiki output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:00 PM EST.*
