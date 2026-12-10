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
- **`ticket_router`** — ticket engine for task tracking and workflow management

### Tool Registry & Execution

The `tools` module maintains a **REGISTRY** of available tools. Key functions:

- `build_system_prompt` — assembles the LLM system prompt from registry metadata
- `reload_registry` — hot-reloads tool definitions at runtime

Tools live in `/home/maynard/lab-runner/tools`. Pending tool invocations are staged in `.pending_tools/`. Recent commits hardened the tool execution pipeline:

- **`create_tool`** — fence/think stripping and syntax retry logic
- **`reset_sandbox`** — verified immutable overlayroot reset tool, gated behind a mutating-tools confirmation gate; passes `homelab-iac` `inventory.ini` and verifies boot timestamp change post-reset

### Watchdog & Heartbeats

A **180-second background hang-watchdog** (`start_watchdog`) is wired into task heartbeats and the ticket engine. If a task stops sending heartbeats within the window, the watchdog flags it — preventing silent hangs from stalling the orchestration loop.

### Push Notifications

The `push_notify` module manages Web Push subscriptions:

- `get_public_key` — returns the VAPID public key
- `save_subscription` / `remove_subscription` — manage browser push subscriptions
- `send_push_async` — fires asynchronous push notifications to subscribed clients

### Topology & Telemetry

- `render_svg` (from `topology`) — renders the network topology as SVG
- `build_topology_json` (from `telemetry_payload`) — builds structured topology data for dashboards

### Web Parser (`web_parser.py`)

A static-analysis module that parses HTML, CSS, and JavaScript source files to extract structural metadata:

- **HTML** — extracts element IDs, classes, `data-*` attributes, script sources, and stylesheet links via `BeautifulSoup`
- **CSS** — extracts custom properties (`--vars`), class selectors, and ID selectors via `tinycss2`
- **JavaScript** — parses functions, DOM selectors, and fetch calls using `tree-sitter` with the JavaScript grammar

This powers the code-aware tooling that lets the AI understand and reason about web codebases.

### Chat Thread Storage

Conversation threads are persisted to `chat_threads.json` (path configurable via `THREADS_STORE_PATH` env var). A thread lock (`THREADS_LOCK`) ensures safe concurrent access. History is capped at `MAX_HISTORY = 16` messages per thread. Context limit defaults to **8192 tokens** (`CTX_LIMIT` env var).

---

## How It's Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) installs system packages, creates directories, sets up the Python venv, and deploys the lab-runner codebase.
2. A **systemd user service** manages the FastAPI process lifecycle under the `maynard` user.
3. On startup, `web.py` initializes the tool registry, starts the metrics collector, and launches the watchdog.

### Data Flow

- **User requests** hit FastAPI on port `8090`, routed to the appropriate handler (chat, wiki, metrics, tickets).
- **Tool calls** are staged in `.pending_tools/`, executed via the harness proxy, and results fed back into the LLM context.
- **Heartbeats** from running tasks are monitored by the watchdog; ticket state is updated accordingly.
- **Push notifications** are sent asynchronously to subscribed browsers when tasks complete or require attention.

### Key Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `CTX_LIMIT` | `8192` | LLM context window size |
| `THREADS_STORE_PATH` | `chat_threads.json` | Thread persistence path |

### Recent Changes (Git Log)

- Renamed `pi4-worker-01` → `worker-01` across telemetry, triage, and inventory
- Added `reset_sandbox` with confirmation gate and boot-timestamp verification
- Hardened `create_tool` against malformed fence/think blocks
- Wired 180s hang-watchdog into task heartbeats and ticket engine

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:32 AM EST.*
