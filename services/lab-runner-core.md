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
- **`metrics_router`** — exposes internal metrics; a background `start_metrics_task` collects telemetry

### Runner (`runner.py`)

The core orchestration engine. It manages conversation state, routes LLM calls, and coordinates tool execution. It is watched alongside `web.py` for live-reload during development.

### Harness — 4-Phase State Machine

Recent refactoring extracted the harness into a strict **4-phase state machine**:

1. **PLAN** — the LLM proposes which tools to call
2. **VALIDATE** — a capability gate checks whether the proposed tools are permitted (enforcing the `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`)
3. **EXECUTE** — approved tools run in sequence
4. **UPDATE_STATE** — results are folded back into conversation context

This design prevents runaway tool execution and ensures mutating tools (those that change lab state) are gated.

### Tool Registry (`tools/`)

Each tool is a standalone Python module in `/home/maynard/lab-runner/tools/`. Tools declare a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. Key tools include:

- **`update_topology_cfg`** — adds/removes node services, mounts, or alert thresholds in `~/lab-runner/telemetry_cfg/` (writes `node_metadata.json` and `thresholds.json`)
- **`sync_rag`** — synchronizes wiki content into the RAG vector store (Qdrant); now includes OtterWiki and sends deleted document paths during incremental sync
- **`router_triage.py`** — routes incoming requests to the correct tool or LLM path

### Watchdog & Ticketing

Recent hardening added:

- **2-stage stall abort** — if a tool execution stalls, the watchdog first warns, then force-aborts
- **Ticket dedup** — prevents duplicate alert tickets for the same condition
- **Max-seq IDs** — ensures ticket IDs are monotonically increasing
- **Secret redaction** — sensitive values are stripped from logs and ticket bodies

### Web Parser (`web_parser.py`)

A static-analysis module that parses HTML, CSS, and JavaScript files in the lab-runner codebase. It uses:

- **BeautifulSoup** for HTML parsing (extracting IDs, classes, data-attributes, scripts, stylesheets)
- **tinycss2** for CSS parsing (extracting custom properties, class/ID selectors)
- **tree-sitter** (JavaScript grammar) for JS parsing (extracting functions, DOM selectors, fetch calls)

This powers automated UI auditing and wiki-generation awareness of the frontend structure.

### Wiki Planner (`_wiki_planner.py`)

Generates and maintains wiki pages by:

- Running RAG queries against relevant source files
- Watching key modules (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) for changes
- Producing structured markdown with tool tables and operational runbooks

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) provisions the user, installs system packages, clones the repo, and creates the Python venv.
2. **Systemd user service** manages the process lifecycle — start, restart, and health monitoring.
3. **Git commits** trigger `sync_rag`, which pushes updated wiki content into **Qdrant** (vector database) for retrieval-augmented generation.

### Data Flow

```
User Browser → FastAPI (:8090) → runner.py → LLM API
                                    ↓
                              Harness (4-phase)
                                    ↓
                              tools/*.py (execute)
                                    ↓
                              telemetry_cfg/ (state)
```

- **Inbound:** HTTP requests hit FastAPI on port 8090.
- **Orchestration:** `runner.py` manages conversation context and delegates to the harness.
- **Tool execution:** The harness validates then executes tools; results update state files.
- **RAG sync:** On every commit, `sync_rag` indexes wiki pages into Qdrant, enabling semantic search during conversations.

### Key File Paths

| Path | Purpose |
|------|---------|
| `~/lab-runner/web.py` | FastAPI entry point |
| `~/lab-runner/runner.py` | Core orchestration |
| `~/lab-runner/tools/` | Tool modules |
| `~/lab-runner/telemetry_cfg/` | Node metadata & thresholds |
| `~/lab-runner/TOOL_CONTRACT.md` | Tool authoring rules |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | The HTTP interface through which the browser and other services communicate with Lab-Runner |
| **CSS** | Cascading Style Sheets | Parsed by `web_parser.py` to audit UI custom properties and selectors |
| **DOM** | Document Object Model | The browser's tree representation of HTML; JS parser extracts DOM selectors for UI awareness |
| **HTML** | HyperText Markup Language | The markup language of web pages; parsed for IDs, classes, and structure |
| **HTTP** | HyperText Transfer Protocol | The protocol underlying all API communication on port 8090 |
| **IaC** | Infrastructure as Code | Ansible playbooks provision the entire Lab-Runner environment declaratively |
| **JS** | JavaScript | Parsed via tree-sitter to extract functions, fetch calls, and DOM interactions |
| **LLM** | Large Language Model | The AI model that powers Raphael's reasoning and tool-planning capabilities |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline/PWA behavior for the Raphael UI |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` indexes wiki content into Qdrant so the LLM can retrieve relevant context during conversations |
| **SPA** | Single-Page Application | `index.html` serves as the SPA shell; all routing happens client-side |
| **SSR** | Server-Side Rendering | FastAPI serves the initial HTML shell; the SPA hydrates client-side |
| **TL

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:09 AM EST.*
