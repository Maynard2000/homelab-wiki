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
| `cluster_health` | Fast read-only health check across all cluster nodes |
| `cluster_temps` | CPU and GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `read_inventory` | List all known machines, IPs, OS, hardware, RAM, GPUs |
| `discover_nodes` | LAN scan to discover SSH-accessible nodes; updates inventory |

### Knowledge & Memory

| Tool | What It Does |
|------|--------------|
| `remember_fact` | Appends a bullet point to `MEMORY.md` |
| `save_skill` | Appends a validated runbook/workflow to `SKILLS.md` |
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_search` | Read-only keyword search across wiki pages |

### Web & External

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |

### Automation & Deployment

| Tool | What It Does |
|------|--------------|
| `create_tool` | Create a new tool module (only on explicit request) |
| `git_sync` | Stage, commit, and push changes in allowed repos |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |
| `code_audit_indexer` | Audit a source file across cluster nodes; build symbol index |

---

## (3) How It Is Deployed and Wired Together

### Orchestrator & Dispatch Flow

1. **Request arrives** → the orchestrator classifies intent using the 4-zone KV cache (short-term context, tool schemas, session state, and long-term memory zones).
2. **Thread lifecycle** manages multi-step conversations: each tool invocation runs within a thread that tracks state, allowing chained calls (e.g., `discover_nodes` → `cluster_health` → `remember_fact`).
3. **`create_tool` gate** — a context-aware check that only activates when the user explicitly says "create," "build," or "make" a new tool. This prevents accidental tool generation during normal operations.

### Error Handling & Safety

- The **harness** wraps every tool execution. If a tool produces a parse or lint error, the harness retries up to **2 consecutive times** before aborting the call. This prevents runaway retry loops while still allowing transient failures to self-heal.
- `_wiki_guard.py` centralizes all path validation and Markdown linting, enforcing rules like the max 4-column mobile table constraint. It provides error recovery so malformed output can be caught and corrected before reaching the user.

### Inventory as Single Source of Truth

Most cluster-facing tools (`audit_node`, `check_docker`, `cluster_health`, `cluster_temps`, `cluster_uptime`, `read_inventory`) read from `~/lab-runner/inventory.json` to determine target nodes, IPs, and capabilities. The `discover_nodes` tool is the only tool that *writes* to inventory — it performs a LAN scan, detects OS/init/hardware/RAM/GPU/Docker status via SSH, and updates both `inventory.json` and `inventory.md`.

### Git Integration

The `git_sync` tool is scoped to two allowed repositories: **raphael** (wiki and tool source) and **homelab-iac** (infrastructure-as-code). It handles staging, committing, and pushing in a single call, keeping the lab's configuration and documentation version-controlled.

### Recent Enhancements

Recent commits have added:

- **Dynamic LLM nodes** and **mode-aware Auto routing** for flexible model selection
- **Dedicated Profile/Machines tabs** and **Agent/Brainstorm/Raw themes** for UI organization
- **Node override** capability allowing per-node parameter customization
- **Chat/Machines/Metrics tabs** for structured output presentation
- **4-zone KV cache architecture** replacing the previous simpler cache, enabling context-aware tool gating and efficient multi-turn conversations

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:19 PM EST.*
