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

### Knowledge & Web

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetch and extract readable plain text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_search` | Read-only keyword search across wiki pages |

### Persistence & Version Control

| Tool | What It Does |
|------|--------------|
| `remember_fact` | Append a bullet point to `MEMORY.md` |
| `save_skill` | Append a validated runbook/workflow to `SKILLS.md` |
| `git_sync` | Stage, commit, and push changes in `raphael` or `homelab-iac` repos |

### Provisioning & Mutation

| Tool | What It Does |
|------|--------------|
| `create_tool` | Build a new tool module (explicit user request only) |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |
| `reset_sandbox` | Immutable overlayroot reset via `homelab-iac` inventory |

---

## (3) How It Is Wired Together

### Tool Dispatch Flow

1. **Request arrives** → orchestrator classifies intent against `TOOL_NAME` / `TOOL_DESC` registry.
2. **`create_tool` gate** → only activates on explicit "create/build/make a tool" phrasing; otherwise bypassed.
3. **`run(**kwargs)`** → matched tool executes in a managed thread; results stream back to the orchestrator.
4. **Error fence** → `create_tool` strips fence/think tokens and retries syntax up to 2 times before aborting.

### Inventory as Single Source of Truth

All cluster-facing tools (`audit_node`, `cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`) read from `~/lab-runner/inventory.json`. The `discover_nodes` tool is the only tool that *writes* to this file—it scans the LAN, detects SSH-accessible hosts, and refreshes both `inventory.json` and `inventory.md`.

### `reset_sandbox` — Mutation Safety

Recent commits hardened `reset_sandbox`:

- It now passes the `homelab-iac` `inventory.ini` to identify target nodes.
- It verifies the boot timestamp actually changes after the overlayroot reset, confirming the operation succeeded.
- It is gated behind the mutating-tools confirmation flow, requiring explicit user approval before execution.

### Background Watchdog

A **180-second hang-watchdog** runs in the background, wired into task heartbeats and the ticket engine. If a tool invocation exceeds 180 seconds without a heartbeat, the watchdog flags it and the ticket engine records the stall.

### Git Integration

The `git_sync` tool operates on two allowed repositories:

- **`raphael`** — the wiki and knowledge base
- **`homelab-iac`** — infrastructure-as-code (Ansible inventories, playbooks)

It stages, commits, and pushes changes, keeping the control plane's local state synchronized with remote origins.

### Node Naming Convention

Per recent commit `da25942`, the worker node formerly named `pi4-worker-01` is now referenced as **`worker-01`** across telemetry metadata, triage logic, and inventory files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:06 AM EST.*
