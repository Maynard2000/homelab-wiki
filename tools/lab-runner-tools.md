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
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU and GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `read_inventory` | List all known machines, IPs, OS, hardware, RAM, GPUs |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |

### Knowledge & Content

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_search` | Read-only keyword search across wiki pages |
| `remember_fact` | Append a bullet point to `MEMORY.md` |
| `save_skill` | Append a validated runbook/workflow to `SKILLS.md` |

### Infrastructure & Deployment

| Tool | What It Does |
|------|--------------|
| `create_tool` | Build a new tool module (explicit user request only) |
| `git_sync` | Stage, commit, and push in `raphael` or `homelab-iac` repos |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |

---

## (3) How It Is Deployed and Wired Together

### Orchestrator & Thread Lifecycle

The orchestrator sits between the user request and the tool modules. It uses a **4-zone KV cache** to maintain context across multi-step interactions:

- **Zone 1** — Session metadata (user intent, active thread ID)
- **Zone 2** — Tool dispatch state (which tool is running, kwargs)
- **Zone 3** — Intermediate results (partial outputs from multi-tool chains)
- **Zone 4** — Persistent memory references (facts, skills, inventory deltas)

Thread lifecycle management ensures that each conversation thread is isolated, with cache zones scoped per-thread to prevent cross-contamination.

### Context-Aware `create_tool` Gate

The `create_tool` tool is gated behind a context-aware check. It will **only** fire when the user explicitly asks to "create," "build," or "make" a new tool. This prevents accidental tool generation during routine operations.

### Error Recovery & Linting

The `_wiki_guard.py` module centralizes:

- **Path validation** — Ensures file paths reference allowed locations
- **Markdown linting** — Enforces formatting rules (including the max 4-column mobile table rule)
- **Tool JSON/Markdown parsing** — Defensive parsing with error recovery
- **Retry cap** — The harness allows a maximum of **2 consecutive** parse/lint errors before halting execution

### Inventory Data Flow

```
discover_nodes → LAN scan → inventory.json + inventory.md
                                    ↓
read_inventory / cluster_* tools ← inventory.json (source of truth)
```

All cluster-level tools (`cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`) read node lists from `inventory.json`. The `discover_nodes` tool is the only tool that mutates the inventory—it scans the local LAN, detects OS, init system, hardware, RAM, GPU, and Docker status, then writes both `inventory.json` and `inventory.md`.

### Git Sync & Wiki Pipeline

- `git_sync` pushes changes to the `raphael` (wiki) or `homelab-iac` (infrastructure) repositories.
- `wiki_read` and `wiki_search` serve as read-only interfaces to the published wiki at `http://wiki.home`.
- The `_wiki_guard` linter runs on every wiki write operation, enforcing structural rules before content is committed.

### Tool Module Interface

Every tool follows a uniform contract:

- `TOOL_NAME` — Unique string identifier
- `TOOL_DESC` — Human-readable description
- `run(**kwargs)` — Entry point accepting keyword arguments, returning structured output

This standard interface allows the orchestrator to dispatch any tool without tool-specific logic, keeping the system modular and extensible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:54 PM EST.*
