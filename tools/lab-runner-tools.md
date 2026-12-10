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
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |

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
| `fetch_url` | Fetch and extract readable text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |

### Deployment & Infrastructure

| Tool | What It Does |
|------|--------------|
| `create_tool` | Create a new tool module (explicit user request only) |
| `git_sync` | Stage, commit, and push changes in allowed repos |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |

---

## (3) How It Is Deployed and Wired Together

### Orchestrator & Thread Lifecycle

The orchestrator sits between the user (or AI assistant) and the tool modules. It uses a **4-zone KV cache** to maintain context across multi-step interactions:

- **Zone 1** – System prompt and persona context
- **Zone 2** – Conversation history and recent turns
- **Zone 3** – Active tool results and intermediate state
- **Zone 4** – Persistent memory (facts, skills, inventory snapshots)

Thread lifecycle management ensures that each conversation thread maintains its own cache zones, preventing cross-contamination between independent tasks.

### Context-Aware `create_tool` Gate

The `create_tool` tool is gated behind explicit user intent. The orchestrator inspects the incoming request and only routes to `create_tool` when the user explicitly says "create," "build," or "make" a new tool. This prevents accidental tool generation during normal operations.

### Error Handling & Retry Cap

The harness wraps every tool invocation with a parse/lint validation layer. If a tool's output fails parsing or linting checks, the harness retries up to **2 consecutive times** before aborting. This cap prevents runaway retry loops that could waste tokens or hang the orchestrator. The `_wiki_guard.py` module centralizes all path validation, Markdown linting, and error recovery logic, ensuring consistent defensive parsing across tools.

### Inventory-Driven Architecture

Most cluster tools (`audit_node`, `check_docker`, `cluster_health`, `cluster_temps`, `cluster_uptime`) read from `inventory.json` to determine target nodes. The `discover_nodes` tool performs LAN scanning via SSH, detects OS, init system, hardware, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md`. This keeps the inventory current without manual editing.

### Git Sync & Wiki Integration

The `git_sync` tool is restricted to two allowed repositories: **raphael** and **homelab-iac**. It handles staging, committing, and pushing in a single operation. Wiki tools (`wiki_read`, `wiki_search`) interface with the `wiki.home` service for read-only documentation access.

### Data Flow Summary

1. User request arrives at the orchestrator
2. Orchestrator classifies intent and selects the appropriate tool
3. Tool executes against target nodes or local resources
4. Output passes through `_wiki_guard` linting/validation
5. On failure: retry up to 2 times, then abort
6. On success: result is cached in Zone 3 and returned to the user

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:09 PM EST.*
