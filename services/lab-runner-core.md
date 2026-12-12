# Lab-Runner Core Engine

## Overview

The **Lab-Runner** is the AI control-plane application running on `ai-master`. It serves as the orchestration layer for the homelab's AI capabilities — handling LLM routing, tool execution, multimodal pipelines, and the Raphael wiki/chat interface. It runs as a Python application under a systemd user service, deployed and managed via Ansible.

---

## What Is Installed & Configured

The Ansible playbook `ai-master.yml` provisions the following on `ai-master`:

| Item | Detail |
|------|--------|
| **User** | `maynard` |
| **App directory** | `/home/maynard/lab-runner` |
| **Tools directory** | `/home/maynard/lab-runner/tools` |
| **Telemetry config** | `/home/maynard/lab-runner/telemetry_cfg` |
| **Systemd user units** | `~/.config/systemd/user/` |
| **Raphael port** | `8090` |
| **Python venv** | Created via `python3-venv` |

**System packages installed:** `ansible`, `git`, `jq`, `python3-venv`.

A dedicated Python virtual environment is created inside the runner directory, and application dependencies are installed into it.

---

## Core Components (Plain English)

### Web Server & API (`web.py` / FastAPI)

The main entry point is a **FastAPI** application serving on port **8090**. It exposes the Raphael chat interface, wiki pages, and internal APIs for the AI orchestration layer. Key routes include:

- `GET /` — serves `index.html` (the main SPA)
- `GET /sw.js` — service worker for offline/PWA support
- `GET /api/threads` — lists conversation threads sorted by last-updated timestamp

The app mounts multiple **routers** that extend its surface area:

- **`profile_router`** — user/profile management
- **`harness_router`** — proxy to the tool harness system
- **`ui_version_router`** — tracks and serves UI version metadata
- **`metrics_router`** — exposes telemetry and health data

### Harness & 4-Phase State Machine (`runner.py`)

The harness is the execution brain. Recent refactoring extracted a clean **4-phase state machine**:

1. **PLAN** — the LLM proposes which tool(s) to call and with what arguments.
2. **VALIDATE** — arguments are checked against the tool contract; safety invariants are enforced (e.g., `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`).
3. **EXECUTE** — the validated tool call is dispatched to the appropriate tool function.
4. **UPDATE_STATE** — results are recorded, conversation state is advanced, and the next turn is prepared.

This separation makes the harness auditable and prevents unsafe mutations from reaching production tools without passing validation.

### Tool Registry (`tools/`)

Each tool is a standalone Python module in `/home/maynard/lab-runner/tools/`. Tools follow a strict **Tool Contract** (`TOOL_CONTRACT.md`): only valid Python code, no markdown explanations outside the contract. Each tool exposes:

- `TOOL_NAME` — unique identifier string
- `TOOL_DESC` — description string used by the LLM for tool selection
- `run(**kwargs)` — the entry-point function

**Example tools from the registry:**

- **`update_topology_cfg`** — tracks, adds, or removes node services/mounts, sets alert thresholds, or edits node role/purpose on the topology. Writes to `~/lab-runner/telemetry_cfg/node_metadata.json` and `thresholds.json`.
- **`sync_rag`** — synchronizes the RAG (Retrieval-Augmented Generation) knowledge base. Now includes OtterWiki and sends deleted document paths during incremental sync. Syncs to **Qdrant** on every commit.

### Wiki Planner (`_wiki_planner.py`)

The wiki planner generates educational deep-dive pages. It watches key source files for changes:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`

When a watched file changes, the planner triggers regeneration of the corresponding wiki page, ensuring documentation stays in sync with code.

### Web Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript source files using:

- **BeautifulSoup** — HTML parsing (extracts IDs, classes, data attributes, scripts, stylesheets)
- **tinycss2** — CSS parsing (extracts custom properties, class/ID selectors)
- **tree-sitter** — JavaScript AST parsing (extracts functions, DOM selectors, fetch calls)

This powers the UI version router and helps track frontend changes across deployments.

### Watchdog & Ticket System

Recent hardening added:

- **2-stage stall abort** — the watchdog detects hung tool executions and can abort in two escalation stages
- **Ticket dedup** — prevents duplicate tickets from being filed for the same issue
- **Max-seq IDs** — ensures ticket IDs use sequential numbering with a maximum bound
- **Secret redaction** — automatically redacts secrets from logs and ticket content

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) provisions the host, installs system packages, creates the `maynard` user, and clones/pulls the `lab-runner` repo.
2. A **Python venv** is created at `/home/maynard/lab-runner/.venv`; dependencies are installed via `pip`.
3. **Systemd user units** in `~/.config/systemd/user/` manage the FastAPI process and any background workers.

### Data Flow

```
User Browser → :8090 (FastAPI/web.py)
                  ├── /api/threads → conversation DB
                  ├── harness_router → runner.py (4-phase state machine)
                  │                      └── tools/*.py (tool execution)
                  ├── metrics_router → telemetry_cfg/
                  └── / (index.html SPA)
                        └── sw.js (service worker)
```

- **RAG sync** runs on every git commit, pushing updated embeddings to **Qdrant** (vector database).
- **Telemetry config** lives in `~/lab-runner/telemetry_cfg/` with `node_metadata.json` and `thresholds.json` as the source of truth for node alerting.
- **Wiki pages** are regenerated by `_wiki_planner.py` when watched source files change, keeping documentation current.

### Key Ports & Services

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Web UI | `8090` | HTTP |
| Qdrant (vector DB) | standard | gRPC/HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | The FastAPI server exposes REST endpoints that the SPA and external tools call to interact with the lab. |
| **AST** | Abstract Syntax Tree | `tree-sitter` parses JavaScript into an AST so the system can statically analyze frontend code for functions, selectors, and fetch calls. |
| **CSS** | Cascading Style Sheets | Parsed via `tinycss2` to extract custom properties and selectors for UI version tracking. |
| **DOM** | Document Object Model | The JS parser extracts DOM selectors to understand how frontend code interacts with the page. |
| **FastAPI** | — (framework name) | The async Python web framework powering the Raphael web server on port 8090. |
| **HTML** | HyperText Markup Language | Parsed via BeautifulSoup to extract structural metadata (IDs, classes, scripts) for the wiki planner and UI tracking. |
| **IaC** | Infrastructure as Code | Ansible playbooks (`ai-master.yml`) define the entire server setup as code — reproducible, version-controlled. |
| **LLM** | Large Language Model | The core AI model that drives tool selection, planning, and conversation in the harness. |
| **PWA

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:51 AM EST.*
