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
- **`metrics_router`** — exposes internal metrics; a background `start_metrics_collector` task runs on startup
- **`ticket_router`** — ticket creation and management via `ticket_routes`

Additional modules wired into the app:

- **`watchdog`** — background watchdog process (`start_watchdog`)
- **`push_notify`** — Web Push notification support (subscribe, unsubscribe, send)
- **`topology`** — renders network topology SVGs
- **`telemetry_payload`** — builds topology JSON for dashboards

### Context Window & Token Management

The engine reads `CTX_LIMIT` from the environment (default **8192** tokens). Recent commits show active tuning:

- `max_tokens` is **clamped dynamically** to fit within the 8K context window
- `n_ctx=active_ctx_limit` is passed to `parse_llama_telemetry` so telemetry reflects the real context budget
- Multi-hop tool loops are **gated to spool tools** to prevent runaway token consumption
- KV-cache system prefix is **preserved** across turns, with `rolling_summary` synced and compaction run **asynchronously**

### Tool Registry & Execution

Tools live in `/home/maynard/lab-runner/tools/`. The `REGISTRY` is loaded at startup via `build_system_prompt` and can be hot-reloaded with `reload_registry`. Pending tool invocations are staged in `.pending_tools/`. A recent commit nudges the model to **retry on tool argument validation errors**, improving reliability of tool calls.

### Search & Parsing (`web_parser.py`)

A dedicated parsing module handles structured extraction from web content:

- **HTML parsing** — extracts IDs, classes, data-attributes, script sources, and stylesheet links via BeautifulSoup
- **CSS parsing** — pulls custom properties (`--vars`), class selectors, and ID selectors via `tinycss2`
- **JS parsing** — uses `tree-sitter` with a JavaScript grammar to extract function declarations, DOM selectors, and fetch calls

A multi-token fallback in `search_output` handles compound patterns that single-token matching would miss.

### Chat Thread Storage

Conversation threads are persisted to `chat_threads.json` (path configurable via `THREADS_STORE_PATH`). History is capped at **16 messages** (`MAX_HISTORY`) to stay within context limits. A thread-level lock (`THREADS_LOCK`) prevents concurrent write corruption.

---

## How It's Wired Together

```
User Browser
    │
    ▼  :8090
┌──────────────────────────────────────┐
│  FastAPI (web.py)                    │
│  ├── profile_router                  │
│  ├── harness_router ──► Tool Harness │
│  ├── ticket_router                   │
│  ├── ui_version_router               │
│  ├── metrics_router                  │
│  ├── push_notify                     │
│  └── static/ (SPA, sw.js)           │
│                                      │
│  Background:                         │
│  ├── start_metrics_collector         │
│  ├── start_watchdog                  │
│  └── async KV compaction             │
└──────────────────────────────────────┘
    │
    ▼
┌─────────────────────┐
│  LLM Backend        │
│  (llama.cpp / API)  │
│  n_ctx = CTX_LIMIT  │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│  tools/ (REGISTRY)  │
│  .pending_tools/    │
└─────────────────────┘
```

**Deployment flow:** Ansible playbook `ai-master.yml` → installs packages → creates directories → sets up Python venv → installs dependencies → configures systemd user service → starts the app on port **8090**. All configuration is idempotent and owned by user `maynard`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:21 PM EST.*
