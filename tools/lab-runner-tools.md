# Lab Runner Tool Suite

## Overview

The **Lab Runner** is a Python-based automation toolkit deployed at `~/lab-runner/` on the control-plane machine. It provides a collection of modular tools that allow the AI assistant (Raphael) to inspect, monitor, and manage the homelab cluster programmatically. Each tool is a self-contained Python module exposing a standard interface: a `TOOL_NAME` string, a `TOOL_DESC` string, and a `run(**kwargs)` entry point. A central **router/triage** system (`router_triage.py`) classifies incoming requests and dispatches them to the correct tool.

---

## (1) What Is Installed and Configured

The suite lives as a directory tree under `~/lab-runner/`:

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
| `~/lab-runner/tools/read_inventory.py` | Reads and returns the Markdown inventory file |
| `~/lab-runner/tools/cluster_health.py` | Role-aware health check across all nodes |
| `~/lab-runner/tools/cluster_temps.py` | Temperature sensor sweep across all nodes |

**Dependencies:**

- **SSH access** to all cluster nodes using the `maynard` user account with `BatchMode=yes` for non-interactive, key-based connections.
- **Python 3** with standard library modules: `concurrent.futures`, `subprocess`, `json`, `pathlib`.
- No systemd units, Docker containers, or cron jobs are associated with the Lab Runner itself — it is invoked on demand by Raphael's tool loop.

---

## (2) What Each Tool Does in Plain English

### `read_inventory`

**Purpose:** Lists all known cluster machines with their IPs, operating systems, hardware specs, RAM, and GPUs.

**How it works:** Reads `~/lab-runner/inventory.md` and returns its contents as a plain string. If the file doesn't exist, it returns a message instructing the user to run `discover_nodes` first. This is the simplest tool — a pure file read with no network calls.

```python
TOOL_NAME = "read_inventory"
TOOL_DESC = "List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from inventory.json."
```

### `cluster_health`

**Purpose:** Runs a fast, role-aware health check across all cluster nodes.

**How it works:**

1. Reads `~/lab-runner/inventory.json` to get the list of nodes.
2. For each node, determines the init system and selects the appropriate failed-service check:
   - **OpenRC nodes** (e.g., Alpine/Gentoo): runs `rc-status --crashed`
   - **systemd nodes** (most others): runs `systemctl --failed --no-legend`
3. Appends a disk-usage check: `df -hP / /boot /boot/efi /boot/firmware` filtered to remove tmpfs/devtmpfs entries and deduplicate by filesystem.
4. SSHes into each node as `maynard@<ip>` with a 3-second connect timeout and 10-second total timeout.
5. Returns combined stdout+stderr per node, formatted with a header showing hostname and IP.

### `cluster_temps`

**Purpose:** Sweeps temperature sensors across all cluster nodes simultaneously.

**How it works:**

1. Reads `~/lab-runner/inventory.json` for the node list.
2. Uses a `ThreadPoolExecutor` with **8 max workers** to SSH into nodes in parallel.
3. Each node check runs sensor commands and returns output or `"no sensor data"` if nothing is found.
4. Results are joined with newlines and returned as a single string.

### `sync_rag`

**Purpose:** Synchronizes documentation files into the Qdrant vector store so Raphael can retrieve them via semantic search.

### `git_sync`

**Purpose:** Keeps the wiki and documentation directories in sync with a Git repository, ensuring version history and remote backups.

### `_wiki_planner`

**Purpose:** Plans and generates wiki pages by discovering subjects, querying the RAG store, and watching source files for changes. It defines a structured list of wiki page subjects, each with:

- A **slug** (output file path, e.g., `architecture/01-overview.md`)
- A **title**
- A **rag_query** string for semantic retrieval
- A list of **source files** to read
- A list of **watch** patterns for change detection

Known planned subjects include:

| Slug | Title |
|------|-------|
| `architecture/01-overview.md` | Homelab Goals & 3-Tier Architecture |
| `architecture/02-rag-and-triage.md` | Triage, Tool Loop & Incremental RAG Pipeline |
| `tools/03-tool-registry.md` | Raphael Tool Registry |
| `runbooks/04-operations-and-roadmap.md` | Operational Runbooks & Future Roadmap |

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is **not** a long-running service. It has no systemd unit, no Docker container, and no scheduled job. It is a collection of Python modules invoked on-demand by Raphael's tool loop when a user request requires cluster interaction.

### SSH Wiring

All network-touching tools share a common SSH pattern:

```
ssh -o BatchMode=yes -o ConnectTimeout=3 maynard@<node_ip> "<commands>"
```

- **User:** `maynard`
- **Auth:** Key-based (no password prompts; `BatchMode=yes` ensures failure rather than hanging)
- **Timeouts:** 3-second connect timeout, 10-second execution timeout
- **Concurrency:** `concurrent.futures.ThreadPoolExecutor` with up to 8 parallel workers

### Data Flow

```
User Request
    │
    ▼
router_triage.py  ──classifies──►  selects tool module
    │
    ▼
tool.run(**kwargs)
    │
    ├── reads inventory.json / inventory.md
    ├── SSHes to nodes (maynard@ip)
    └── returns result string
    │
    ▼
Raphael formats response to user
```

### Wiki & RAG Pipeline

The `_wiki_planner.py` tool connects the Lab Runner to the documentation system:

1. **Discovery:** `discover_subjects()` returns a structured list of planned wiki pages with associated source files and RAG queries.
2. **Source files** are read from paths under `IAC_DIR` (infrastructure-as-code directory) and `RUNNER_DIR` (the `~/lab-runner/` directory itself).
3. **RAG queries** are sent to the Qdrant vector store (populated by `sync_rag.py`) to retrieve relevant context.
4. **Watch patterns** allow incremental regeneration when source files change.
5. **`git_sync.py`** ensures the generated wiki pages are committed and pushed, maintaining version history.

### Key Configuration Points

| Setting | Value | Location |
|---------|-------|----------|
| SSH user | `maynard` | Hardcoded in tool modules |
| SSH batch mode | `yes` | `-o BatchMode=yes` flag |
| Connect timeout | 3 seconds | `-o ConnectTimeout=3` |
| Execution timeout | 10 seconds | `subprocess.run(..., timeout=10)` |
| Thread pool size | 8 workers | `ThreadPoolExecutor(max_workers=8)` |
| Inventory path | `~/lab-runner/inventory.json` | `INV_JSON` constant |
| Inventory markdown | `~/lab-runner/inventory.md` | `INV_MD` constant |

The entire suite is self-contained, requires no external package installations beyond Python 3's standard library, and operates entirely through SSH and local file reads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:27 PM EST.*
