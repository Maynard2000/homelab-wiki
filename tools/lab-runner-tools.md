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

### Knowledge & Web

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetch and extract readable plain text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |
| `wiki_read` | List or read Markdown pages on `wiki.home` |
| `wiki_search` | Read-only keyword search across wiki pages |

### Persistence & Workflow

| Tool | What It Does |
|------|--------------|
| `remember_fact` | Append a bullet point to `MEMORY.md` |
| `save_skill` | Append a validated runbook/workflow to `SKILLS.md` |
| `git_sync` | Stage, commit, and push changes in `raphael` or `homelab-iac` repos |

### Provisioning & Mutation

| Tool | What It Does |
|------|--------------|
| `create_tool` | Build a new tool module (only on explicit user request) |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |
| `reset_sandbox` | Immutable overlayroot reset via `homelab-iac` inventory |

---

## (3) How It Is Wired Together

### Tool Interface Contract

Every tool module under `~/lab-runner/tools/` exposes three attributes:

- **`TOOL_NAME`** — unique string identifier (e.g., `"cluster_health"`)
- **`TOOL_DESC`** — human-readable description used by the orchestrator for intent matching
- **`run(**kwargs)`** — the entry point that executes the tool logic and returns a result string

### Orchestrator & Dispatch Flow

1. **Intent classification** — incoming requests are matched against `TOOL_DESC` strings to select the correct tool.
2. **`create_tool` gate** — hardened with fence/think stripping and syntax retry logic (commit `4cea7fc`); only fires on explicit "create/build/make a tool" requests.
3. **Error cap** — consecutive parse/lint errors are capped at 2 retries before the harness aborts.
4. **Thread lifecycle** — managed via the 4-zone KV cache to maintain context across multi-step invocations.

### Safety & Confirmation Gates

- **`reset_sandbox`** (commit `e79e263`) is wired into the mutating-tools confirmation gate, requiring explicit user approval before execution.
- It passes the `homelab-iac` `inventory.ini` and verifies a boot timestamp change post-reset (commit `3aa41d3`), ensuring the overlayroot reset actually took effect.
- `reset_sandbox` leverages the immutable overlayroot pattern — the node's root filesystem is ephemeral, so a reset is a clean reboot to a known-good base image.

### Background Watchdog

A **180-second background hang-watchdog** is wired into task heartbeats and the ticket engine (commit `5bd72a6`). If a tool invocation exceeds 180 seconds without a heartbeat, the watchdog triggers and the task is flagged.

### Inventory as Single Source of Truth

`inventory.json` is the canonical machine list consumed by nearly every tool (`audit_node`, `cluster_health`, `discover_nodes`, `read_inventory`, etc.). The `discover_nodes` tool can repopulate it by scanning the LAN. The `homelab-iac` repository's `inventory.ini` is used by `reset_sandbox` for Ansible-style targeting.

### Git Integration

The `git_sync` tool supports two allowed repositories:

- **`raphael`** — the wiki and knowledge base
- **`homelab-iac`** — infrastructure-as-code (playbooks, inventory, provisioning configs)

### Node Naming

Per commit `da25942`, the node formerly named `pi4-worker-01` is now referenced as **`worker-01`** across telemetry metadata, triage logic, and inventory files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:38 PM EST.*
