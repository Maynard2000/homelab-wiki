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
   - If `init` is `"openrc"` (Alpine-based nodes), it runs `rc-status --crashed`.
   - Otherwise (systemd-based nodes), it runs `systemctl --failed --no-legend`.
3. It also checks disk usage across `/`, `/boot`, `/boot/efi`, and `/boot/firmware`, filtering out `tmpfs` and `devtmpfs` entries and deduplicating by filesystem.
4. All checks are joined into a single command string and executed over SSH as `maynard@<ip>` with a 10-second timeout and a 3-second connect timeout.
5. Results are collected concurrently using a `ThreadPoolExecutor` with up to 8 workers, then concatenated into a single report.

### `cluster_temps`

**Purpose:** Gathers temperature sensor data from every node in the cluster.

**How it works:** Uses the same SSH pattern as `cluster_health` — connecting to each node as `maynard@<ip>` with `BatchMode=yes` and a 3-second connect timeout. It runs sensor-reading commands, captures stdout/stderr, and falls back to `"no sensor data"` if nothing is returned. Results are formatted per-host with a header like `=== hostname (ip) ===` and collected in parallel via `ThreadPoolExecutor(max_workers=8)`.

### `sync_rag`

**Purpose:** Synchronizes documentation files into the Qdrant vector store so that RAG queries can retrieve up-to-date information.

**How it works:** Referenced in the wiki planner's subject definitions alongside `router_triage.py` and `git_sync.py` as part of the "Triage, Tool Loop & Incremental RAG Pipeline." It watches for changes to key files and pushes updated content into Qdrant embeddings.

### `git_sync`

**Purpose:** Keeps the wiki and documentation in sync with a Git repository, ensuring version control and remote backup of all documentation.

**How it works:** Paired with `sync_rag.py` in the pipeline — documentation changes are committed to Git and then indexed into the vector store.

### `_wiki_planner`

**Purpose:** Plans and generates wiki pages by discovering subjects, mapping them to source files, and querying the RAG store for relevant context.

**How it works:** The `discover_subjects()` function returns a list of subject dictionaries, each containing:
- A **slug** (output file path, e.g., `architecture/01-overview.md`)
- A **title** (e.g., "Homelab Goals & 3-Tier Architecture")
- A **rag_query** string used to search the vector store for relevant context
- A list of **source files** to watch (from `IAC_DIR` and `RUNNER_DIR`)
- A **watch** list of filenames to monitor for changes

The planner also includes an `_tool_table()` helper that generates a complete tool registry table from `router_triage.py`.

---

## (3) How It Is Deployed and Wired Together

### SSH Connectivity Layer

Every network-touching tool uses the same SSH invocation pattern:

```
ssh -o BatchMode=yes -o ConnectTimeout=3 maynard@<ip> "<commands>"
```

- **`BatchMode=yes`** prevents interactive password prompts — the connection must succeed via key-based auth or fail immediately.
- **`ConnectTimeout=3`** ensures a 3-second ceiling on connection establishment.
- **`subprocess.run(..., timeout=10)`** caps total execution time at 10 seconds per node.

### Concurrency Model

Tools that fan out across nodes use `concurrent.futures.ThreadPoolExecutor` with `max_workers=8`. Each node check runs in its own thread, and results are collected via `pool.map()`, then joined into a single string output. This keeps the full-cluster health check fast even with many nodes.

### Data Flow

```
inventory.json  ──►  cluster_health / cluster_temps  ──►  SSH to nodes  ──►  results
inventory.md    ──►  read_inventory                  ──►  (file read only)
source files    ──►  _wiki_planner                   ──►  RAG query + file watch
docs            ──►  sync_rag                        ──►  Qdrant vector store
docs            ──►  git_sync                        ──►  Git remote
```

### Tool Interface Contract

Every tool module exports three things:

| Export | Type | Purpose |
|--------|------|---------|
| `TOOL_NAME` | `str` | Unique identifier for routing |
| `TOOL_DESC` | `str` | Human-readable description used by the triage system |
| `run(**kwargs)` | function | Entry point that accepts keyword arguments and returns a string result |

The `router_triage.py` dispatcher reads these exports to classify incoming requests and route them to the correct tool. The wiki planner's `tools/03-tool-registry.md` subject specifically watches `router_triage.py` to keep the tool registry table current.

### Wiki Planning Pipeline

The `_wiki_planner` connects the tool suite to the documentation system. It maps subjects to source files across two directories — `IAC_DIR` (infrastructure-as-code) and `RUNNER_DIR` (the lab runner itself) — and uses RAG queries to pull relevant context from Qdrant. The subjects cover architecture overviews, the triage/RAG pipeline, the tool registry, and operational runbooks, ensuring the wiki stays synchronized with the live state of the cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:55 PM EST.*
