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

### Harness State Machine (`runner.py`)

The runner implements a **4-phase state machine** (recently refactored in commit `3b90bcc`):

1. **PLAN** — the LLM reasons about what to do next
2. **VALIDATE** — proposed actions are checked against safety invariants and the tool registry
3. **EXECUTE** — approved tool calls are dispatched
4. **UPDATE_STATE** — results are recorded, conversation state is advanced

This replaces the older monolithic loop and makes each phase independently testable and observable.

### Tool Registry (`router_triage.py` / `tools/`)

Each tool lives as a standalone Python module in `/home/maynard/lab-runner/tools/`. The registry discovers them, exposes their `TOOL_NAME` and `TOOL_DESC`, and the triage router selects which tool to invoke based on the LLM's intent. Tools follow a strict **Tool Contract** (`TOOL_CONTRACT.md`): valid Python only, no markdown outside code, typed arguments, and a `run()` entry point.

Example tools from the current tree:

- **`update_topology_cfg`** — adds/removes node services, mounts, or alert thresholds in `telemetry_cfg/`
- **`sync_rag`** — synchronizes wiki content and OtterWiki pages into the Qdrant vector store on every commit

### Watchdog & Ticketing

A watchdog monitors the runner for stalls. Recent hardening (`dac8ccd`) added:

- **2-stage stall abort** — a soft warning fires first; if the stall persists, a hard abort kills and restarts the process
- **Ticket dedup** — prevents duplicate alert tickets for the same incident
- **Max-seq IDs** — ensures ticket IDs are monotonically increasing
- **Secret redaction** — strips credentials and tokens from any logged or ticketed output

### RAG Pipeline (`sync_rag.py`)

The RAG (Retrieval-Augmented Generation) pipeline keeps the vector database current:

- Syncs all wiki pages and **OtterWiki** entries into **Qdrant** on every git commit
- Sends **deleted document paths** during incremental sync to keep the index clean
- `rag_search` runs inline when verified lessons match, avoiding unnecessary LLM round-trips

### Web Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript to extract structural metadata:

- **HTML** — extracts element IDs, classes, `data-*` attributes, script sources, and stylesheet links via BeautifulSoup
- **CSS** — walks the rule tree (via `tinycss2`) to collect CSS custom properties (`--vars`), class selectors, and ID selectors
- **JavaScript** — uses **tree-sitter** with the JavaScript grammar to find function declarations, DOM ID references, selectors, and `fetch()` calls

This powers the wiki planner's ability to understand front-end code structure without executing it.

### Wiki Planner (`_wiki_planner.py`)

The planner generates and maintains wiki pages. It defines page slugs (e.g., `tools/03-tool-registry.md`, `runbooks/04-operations-and-roadmap.md`), each with:

- A **RAG query** to fetch relevant context
- A list of **source files** to watch for changes
- **Extra context** injection (e.g., the full tool table)

It watches key files like `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` for drift.

---

## How It's Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) provisions the host, creates the `maynard` user, clones the repo, sets up the venv, and installs systemd user units.
2. **Systemd** manages the process lifecycle — start, restart on failure, and log rotation.
3. **Git commits** trigger `sync_rag`, which pushes updated embeddings into Qdrant.

### Data Flow

```
User Browser ──:8090──▶ FastAPI (web.py)
                            │
                            ├──▶ Harness Router ──▶ runner.py (4-phase state machine)
                            │                           │
                            │                           ├──▶ Tool Registry ──▶ tools/*.py
                            │                           │
                            │                           └──▶ LLM API (routing)
                            │
                            ├──▶ RAG Search ◀── Qdrant (vector DB)
                            │
                            └──▶ Metrics / Telemetry ◀── telemetry_cfg/
```

### Key Ports & Paths

- **Port 8090** — Raphael web interface and API
- **`/home/maynard/lab-runner/`** — application root
- **`/home/maynard/lab-runner/telemetry_cfg/`** — node metadata (`node_metadata.json`) and alert thresholds (`thresholds.json`)
- **`~/.config/systemd/user/`** — systemd unit files for the runner service

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | The FastAPI server exposes REST endpoints that the browser and internal services call |
| **CSS** | Cascading Style Sheets | Parsed by `web_parser.py` to extract custom properties and selectors for wiki planning |
| **DOM** | Document Object Model | The JS parser finds DOM ID references to understand front-end structure |
| **LLM** | Large Language Model | The core AI model the runner routes prompts to for reasoning and tool selection |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline/PWA capabilities in the Raphael UI |
| **RAG** | Retrieval-Augmented Generation | The pipeline that keeps Qdrant in sync so the LLM can retrieve relevant wiki context |
| **SPA** | Single-Page Application | `index.html` serves as the SPA shell for the Raphael chat/wiki interface |
| **SQL** | Structured Query Language | Not used directly

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:41 AM EST.*
