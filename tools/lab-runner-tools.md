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

The orchestrator implements a **4-zone KV cache architecture** with thread lifecycle management, ensuring efficient context handling across multi-step tool invocations. The `create_tool` gate is context-aware: it only fires when the user explicitly asks to create, build, or make a new tool.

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
| `read_inventory` | List all known cluster machines from inventory.json |

### Knowledge & Memory

| Tool | What It Does |
|------|--------------|
| `remember_fact` | Appends a bullet point to MEMORY.md |
| `save_skill` | Appends a validated runbook to SKILLS.md |
| `wiki_read` | List or read Markdown pages on wiki.home |
| `wiki_search` | Read-only keyword search across wiki pages |

### External & Web

| Tool | What It Does |
|------|--------------|
| `fetch_url` | Fetch and extract plain text from an HTTP/HTTPS URL |
| `web_search` | Search the public web for docs, releases, troubleshooting |

### Infrastructure & Deployment

| Tool | What It Does |
|------|--------------|
| `git_sync` | Stage, commit, and push changes in allowed repos |
| `stage_netboot` | Stage a hands-free netboot profile on the PXE server |

### Tool Creation

| Tool | What It Does |
|------|--------------|
| `create_tool` | Build a new tool module (only on explicit request) |

---

## (3) How It Is Deployed and Wired Together

### Orchestrator & Thread Lifecycle

The orchestrator sits at the top of the call chain. It uses a **4-zone KV cache** to maintain context across multi-step tool invocations:

- **Zone 1** — System prompt and persona context
- **Zone 2** — Conversation history and recent turns
- **Zone 3** — Active tool results and intermediate state
- **Zone 4** — Persistent memory (MEMORY.md, SKILLS.md references)

Thread lifecycle management ensures that each conversation thread is properly scoped, with cache zones flushed or rotated as needed to stay within context limits.

### Tool Dispatch & Error Handling

When a request arrives, the orchestrator classifies intent and routes to the matching tool module. Key guardrails:

- **`create_tool` gate** — Only fires on explicit user intent to build a new tool; prevents accidental tool creation.
- **Harness retry cap** — Consecutive tool parse or lint errors are capped at **2 retries** before the harness aborts and surfaces the error. This prevents runaway retry loops.
- **`_wiki_guard.py`** — Centralizes path validation, Markdown linting, and error recovery for all wiki-related tools. It enforces a max 4-column mobile table linter and provides defensive JSON/Markdown parsing with graceful fallback.

### Inventory Data Flow

```
discover_nodes → LAN scan → inventory.json + inventory.md
                                    ↓
read_inventory / cluster_health / cluster_temps / etc.
                                    ↓
                          Read from inventory.json
```

All cluster-facing tools (`cluster_health`, `cluster_temps`, `cluster_uptime`, `check_docker`, `audit_node`) read node addresses from `inventory.json`. The `discover_nodes` tool is the sole writer — it scans the local LAN for SSH-accessible hosts, detects OS, init system, hardware, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md`.

### Git Sync & Wiki Integration

- **`git_sync`** stages, commits, and pushes changes in two allowed repositories: `raphael` (wiki content) and `homelab-iac` (infrastructure-as-code).
- **`wiki_read`** and **`wiki_search`** interact with the wiki served at `http://wiki.home`, providing read-only access to all Markdown documentation pages.
- **`remember_fact`** and **`save_skill`** persist knowledge to `MEMORY.md` and `SKILLS.md` respectively, building a growing institutional memory for the assistant.

### Recent Changes (Periodic Review)

Recent commits reflect ongoing hardening:

- **4-zone KV cache** and thread lifecycle added to the orchestrator for better context management.
- **Retry cap** at 2 consecutive parse/lint errors prevents infinite loops in the harness.
- **`_wiki_guard.py`** was refactored to centralize all path/Markdown linting and error recovery, replacing scattered per-tool validation logic.
- **Node inventory** was updated via a discovery run, keeping the cluster state current.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:48 AM EST.*
