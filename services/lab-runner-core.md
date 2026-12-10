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
- **`metrics_router`** — exposes internal metrics; a background `start_metrics_collector()` runs at startup
- **`kv_lifecycle_router`** — key-value store lifecycle management (from `kv_lifecycle_routes`)

### Static Frontend (`static/`)

The browser-facing UI lives in `static/` and includes:

- **`app.js`** — Main client-side logic (chat, tab navigation, topology modal, multimodal controls)
- **`topology_modal.js` / `topology_modal.css`** — Dynamic topology visualization
- **`sw.js`** — Service worker for PWA capabilities
- **`openers/`** — Static assets for file/media openers

### Parser & Code Intelligence (`web_parser.py`)

A multi-language parser module providing deep code analysis using:

- **HTML parsing** — via `BeautifulSoup`; extracts element IDs, classes, `data-*` attributes, script sources, and stylesheet links
- **CSS parsing** — via `tinycss2`; extracts CSS custom properties (`--vars`), class selectors, and ID selectors
- **JavaScript parsing** — via `tree-sitter` with the `tree_sitter_javascript` grammar; walks the AST to extract function declarations, DOM ID references, DOM selectors, and `fetch()` calls

This parser powers the wiki's code-intelligence features, enabling structural analysis of the homelab's own frontend code.

### Autonomous Ticket RCA Engine

A recent addition (commits `faf02b0`, `54340c6`) provides an **autonomous root-cause analysis engine** for service tickets. It processes tickets via JSON, with thinking tokens disabled for structured output, and persists results to a **Mailbox tab** on the homepage.

### Agent Mutation Confirmation Gate

Commit `8c70cff` introduced a **confirmation gate** for agent-initiated mutations — destructive or state-changing actions require explicit user confirmation before execution. Commit `2edbf5b` added inheritance of prior user intent and tool context on confirmation turns, so the agent retains conversational continuity across the confirm/deny boundary.

### Smart Task Routing

Recent commits added intelligent routing logic:

- **Heavy tasks** (audits, scans) are routed to `agx-orin` with a **65K context window** (commits `c0abe0c`, `264c98b`)
- **Policy questions** skip tool invocation entirely to reduce latency
- **Tool output size** is capped for audit/scan tasks to prevent context overflow

---

## How It's Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) installs system packages, creates directories (`lab-runner/`, `tools/`, `systemd/user/`), and sets up the Python venv
2. The app code is pulled into `/home/maynard/lab-runner`
3. A **systemd user service** manages the FastAPI process lifecycle

### Internal Data Flow

```
Browser → FastAPI :8090
  ├── / → static/index.html (SPA)
  ├── /api/threads → thread store (JSON)
  ├── profile_router → user profiles
  ├── harness_router → tool harness proxy
  ├── metrics_router → metrics collector (background)
  └── kv_lifecycle_router → KV store management
```

### Key Libraries

- **FastAPI** — async web framework
- **BeautifulSoup** — HTML parsing
- **tinycss2** — CSS parsing
- **tree-sitter** — JavaScript AST parsing
- **jq** — JSON processing (system-level)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:29 AM EST.*
