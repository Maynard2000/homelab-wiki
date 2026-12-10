# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system supports dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine** (ticket RCA investigator grounded in cluster profile and registered tools), a **180-second background hang-watchdog** wired into task heartbeats, and a verified **`reset_sandbox`** tool for immutable overlayroot resets. Smart routing logic sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

---

## Installed Tools

The following tools are registered and available to the agent harness:

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline & disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU & GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `create_tool` | Scaffold a new tool (only on explicit user request) |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `read_inventory` | Read and return the current cluster inventory state |
| `reset_sandbox` | Immutable overlayroot reset with boot-timestamp verification |
| `scan_source_directories` | Deep file scan of source repos with content hashing |

---

## What Each Tool Does (Plain English)

- **`audit_node`** — Connects to a single node listed in `inventory.json`, runs safe read-only commands (disk usage, baseline checks), and returns a summary report.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes.
- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes.
- **`create_tool`** — Scaffolds a new tool file. Only invoked when the user explicitly asks to create or build a new tool. Recent hardening adds fence/think stripping and syntax retry logic.
- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.
- **`fetch_url`** — Fetches a URL and extracts readable plain text from the response.
- **`read_inventory`** — Reads and returns the current cluster inventory state without modification.
- **`reset_sandbox`** — Performs an immutable overlayroot reset on a target node. It passes the `homelab-iac` `inventory.ini` and verifies the boot timestamp changed after reset, confirming the node rebooted cleanly. This tool is gated behind a mutating-tools confirmation gate.
- **`scan_source_directories`** — Performs a deep file scan of source repositories with content hashing for change detection.

---

## How It Is Wired Together

### Tool Execution Model

Each tool is a Python module under `lab-runner/tools/`. Tools load node targets from `~/lab-runner/inventory.json` and connect over SSH using credentials defined in `config.py` (`SSH_USER`, `SSH_KEY_PATH`). Output is capped (e.g., `_MAX_OUTPUT = 10_000` characters) to prevent context overflow.

### Key Data Flows

- **Inventory** — `inventory.json` is the single source of truth for node hostnames, IPs, and metadata. `discover_nodes` updates it; all other tools read from it.
- **Ticket Engine** — An autonomous RCA investigator uses the cluster profile and registered tools to diagnose service failures. Tickets persist via a homepage Mailbox tab.
- **Hang Watchdog** — A 180-second background watchdog monitors task heartbeats. If a tool exceeds the threshold without responding, the watchdog triggers and logs the hang in the ticket engine.
- **LLM Routing** — Heavy tasks route to `agx-orin` (65K context window). Policy-only questions skip tool invocation entirely.

### Recent Changes (from commits)

- `reset_sandbox` added to the mutating-tools confirmation gate — requires explicit user approval before execution.
- `reset_sandbox` now passes `homelab-iac` `inventory.ini` and verifies boot timestamp change post-reset.
- `create_tool` hardened with fence/think stripping and syntax retry to prevent malformed tool scaffolds.
- `pi4-worker-01` renamed to `worker-01` across telemetry metadata, triage, and inventory files.
- 180s background hang-watchdog wired into task heartbeats and the ticket engine.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:35 AM EST.*
