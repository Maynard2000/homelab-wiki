# Lab Runner Tool Suite

## Overview

The **Lab Runner** is a Python-based automation toolkit that lives at `~/lab-runner/` on the control-plane machine. It provides a collection of modular tools that allow the AI assistant (Raphael) to inspect, monitor, and manage the homelab cluster programmatically. Each tool is a self-contained Python module with a standard interface: a `TOOL_NAME`, a `TOOL_DESC`, and a `run(**kwargs)` entry point. The tools are orchestrated by a central **router/triage** system (`router_triage.py`) that classifies incoming requests and dispatches them to the appropriate tool.

---

## (1) What Is Installed and Configured

The Lab Runner suite is deployed as a directory tree under `~/lab-runner/` with the following structure:

| Path | Purpose |
|------|---------|
| `~/lab-runner/` | Root directory for the entire tool suite |
| `~/lab-runner/tools/` | Directory containing all individual tool modules |
| `~/lab-runner/inventory.json` | Machine-readable cluster inventory (nodes, IPs, hostnames, init systems, Docker status) |
| `~/lab-runner/inventory.md` | Human-readable cluster inventory in Markdown |
| `~/lab-runner/router_triage.py` | Central dispatcher that classifies requests and routes to tools |
| `~/lab-runner/config.py` | Configuration for the runner |
| `~/lab-runner/tools/sync_rag.py` | Synchronizes documentation into the RAG (Qdrant) vector store |
| `~/lab-runner/tools/git_sync.py` | Keeps the wiki and documentation in sync with Git |
| `~/lab-runner/tools/_wiki_planner.py` | Plans and generates wiki pages from live sources |

The suite depends on **SSH access** to all cluster nodes (using the `maynard` user account with `BatchMode=yes` for non-interactive connections) and **Python 3** with standard library modules (`concurrent.futures`, `subprocess`, `json`, `pathlib`).

---

## (2) What Each Tool Does in Plain English

### `read_inventory`

**Purpose:** Lists all known cluster machines with their IPs, operating systems, hardware specs, RAM, and GPUs.

**How it works:** Reads the file `~/lab-runner/inventory.md` and returns its contents as a string. If the file doesn't exist, it tells the user to run `discover_nodes` first. This is the simplest tool — a pure file read with no network calls.

### `cluster_health`

**Purpose:** Runs a fast, role-aware health check across all cluster nodes.

**How it works:**
1. Reads `~/lab-runner/inventory.json` to get the list of nodes.
2. For each node, determines the init system:
   - If the node uses **OpenRC** (e.g., Alpine/Gentoo-based systems), it runs `rc-status --crashed` to find failed services.
   - Otherwise, it runs `systemctl --failed --no-legend` to find failed systemd units.
3. It also checks disk usage across `/`, `/boot`, `/boot/efi`, and `/boot/firmware` using `df -hP`, filtering out tmpfs and devtmpfs entries and deduplicating by filesystem.
4. Results are collected per-node and returned as a combined report.

This tool is **init-system aware**, meaning it correctly handles heterogeneous clusters where some nodes run OpenRC and others run systemd.

### `cluster_temps`

**Purpose:** Reads temperature sensor data from all cluster nodes simultaneously.

**How it works:**
1. Reads `~/lab-runner/inventory.json` for the node list.
2. Uses a `ThreadPoolExecutor` with up to **8 workers** to SSH into each node in parallel.
3. Each SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` seconds, connecting as `maynard@<ip>`.
4. If a node returns no sensor data, it reports `"no sensor data"`.
5. Results are formatted as `=== hostname (ip) ===` followed by the raw sensor output.

This is a fast, parallel thermal monitoring tool designed for quick cluster-wide temperature checks.

### `sync_rag`

**Purpose:** Synchronizes documentation files into the **Qdrant** vector database so that the RAG (Retrieval-Augmented Generation) pipeline can search over them.

**How it works:** Referenced in the wiki planner as a key component of the triage and RAG pipeline. It watches files like `router_triage.py`, `web.py`, and `git_sync.py` for changes and keeps the vector store up to date.

### `git_sync`

**Purpose:** Keeps the wiki and documentation repository in sync with Git, ensuring that changes are committed and pushed.

### `_wiki_planner`

**Purpose:** An internal planning module that discovers which wiki subjects need to be generated or updated. It defines a list of subjects, each with:
- A **slug** (file path for the wiki page)
- A **title**
- A **rag_query** (search terms to pull relevant context)
- A list of **source files** to read
- A list of **watch** files that trigger regeneration on change

The planner currently tracks these subjects:

| Slug | Title |
|------|-------|
| `architecture/01-overview.md` | Homelab Goals & 3-Tier Architecture |
| `architecture/02-rag-and-triage.md` | Triage, Tool Loop & Incremental RAG Pipeline |
| `tools/03-tool-registry.md` | Raphael Tool Registry |
| `runbooks/04-operations-and-roadmap.md` | Operational Runbooks & Future Roadmap |

---

## (3) How It Is Deployed and Wired Together

### Data Flow

```
User Request
    │
    ▼
router_triage.py  ──classifies──►  Tool Selection
    │                                  │
    │         ┌──────────────────────┤
    │         ▼                      ▼
    │   read_inventory        cluster_health
    │         │                      │
    │         ▼                      ▼
    │   inventory.md          SSH to nodes
    │                         (maynard@ip)
    │
    │         ┌──────────────────────┤
    │         ▼                      ▼
    │   cluster_temps          sync_rag / git_sync
    │         │                      │
    │         ▼                      ▼
    │   SSH parallel           Qdrant / Git
    │   (ThreadPool x8)
    │
    ▼
Wiki Pages (generated by _wiki_planner)
```

### Key Wiring Details

| Aspect | Detail |
|--------|--------|
| **SSH User** | `maynard` on all cluster nodes |
| **SSH Options** | `BatchMode=yes`, `ConnectTimeout=3` |
| **Parallelism** | `ThreadPoolExecutor(max_workers=8)` for temperature checks |
| **Timeouts** | 10-second subprocess timeout per node |
| **Inventory Source** | `inventory.json` (structured) and `inventory.md` (human-readable) |
| **Init Detection** | Per-node `init` field in inventory determines OpenRC vs. systemd |
| **Wiki Generation** | `_wiki_planner.py` watches source files and regenerates pages when changes are detected |
| **RAG Backend** | Qdrant vector database, synced via `sync_rag.py` |

### Tool Interface Contract

Every tool module exposes three things:

1. **`TOOL_NAME`** — a string identifier (e.g., `"read_inventory"`, `"cluster_health"`)
2. **`TOOL_DESC`** — a human-readable description used by the triage router to decide which tool to invoke
3. **`run(**kwargs) -> str`** — the entry point that executes the tool and returns results as a string

This uniform interface allows `router_triage.py` to dynamically select and invoke any tool based on the user's request, forming a **tool loop** where the AI can chain multiple tool calls together to answer complex questions about the cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:51 PM EST.*
