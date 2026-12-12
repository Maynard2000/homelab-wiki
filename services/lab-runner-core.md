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
- **`metrics_router`** — exposes telemetry and health metrics

### Harness State Machine (`runner.py`)

The runner executes a **4-phase state machine** (recently refactored in commit `3b90bcc`):

1. **PLAN** — the LLM proposes which tool(s) to call and with what arguments.
2. **VALIDATE** — arguments are checked against the tool contract; safety invariants are enforced (see `TOOL_CONTRACT.md`).
3. **EXECUTE** — the validated tool call is dispatched to the appropriate tool module.
4. **UPDATE_STATE** — results are recorded, conversation state is advanced, and the next turn is prepared.

This replaces the older monolithic loop and makes each phase independently testable and auditable.

### Tool System (`tools/`)

Each tool is a standalone Python module in `/home/maynard/lab-runner/tools/` that exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. The tool registry is auto-discovered. Key tools include:

- **`update_topology_cfg.py`** — manages node metadata, services, mounts, and alert thresholds in `telemetry_cfg/`. Writes to `node_metadata.json` and `thresholds.json`.
- **`sync_rag.py`** — synchronizes wiki content into the RAG vector store (Qdrant). Now includes OtterWiki and sends deleted document paths for incremental sync (commits `dfe0085`, `aafa184`).
- **`capability_gate.py`** — gates which tools the LLM can invoke based on context.
- **`router_triage.py`** — routes incoming requests to the correct tool or handler.
- **`history_budget.py`** — manages conversation history token budgets.

### Watchdog & Ticketing

A watchdog subsystem monitors for stalls and aborts hung operations using a **2-stage stall abort** mechanism (commit `dac8ccd`). Ticket deduplication and max-sequence IDs prevent duplicate alerts, and secret redaction ensures sensitive data never leaks into tickets.

### Wiki Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript to extract structural metadata:

- **HTML** — extracts element IDs, classes, `data-*` attributes, script sources, and stylesheet links via BeautifulSoup.
- **CSS** — extracts custom properties (`--vars`), class selectors, and ID selectors via `tinycss2`.
- **JavaScript** — parses function declarations, DOM selectors, and `fetch()` calls using `tree-sitter` with the JavaScript grammar.

This powers the wiki's ability to understand and index front-end code.

### RAG Pipeline

The RAG (Retrieval-Augmented Generation) system keeps Qdrant in sync with the wiki. On every commit, `sync_rag.py` runs and:

- Indexes OtterWiki content alongside the main wiki.
- Sends deleted document paths so stale vectors are pruned.
- Keeps `rag_search` inline when verified lessons match (commit `c3af6f0`).

---

## How It's Wired Together

### Data Flow

```
User Browser → FastAPI (port 8090)
  → router_triage.py (routes request)
    → runner.py (4-phase state machine)
      → capability_gate.py (tool permission check)
      → tools/*.py (tool execution)
      → sync_rag.py → Qdrant (vector store)
  → web_parser.py (static analysis for wiki indexing)
```

### Key File Relationships

| File | Role |
|------|------|
| `web.py` | FastAPI app, port 8090 |
| `runner.py` | 4-phase harness state machine |
| `router_triage.py` | Request routing & tool dispatch |
| `capability_gate.py` | Tool permission enforcement |
| `history_budget.py` | Token budget management |
| `sync_rag.py` | Wiki → Qdrant vector sync |
| `web_parser.py` | HTML/CSS/JS static analysis |
| `TOOL_CONTRACT.md` | Tool authoring rules |

### Telemetry Config

The `telemetry_cfg/` directory holds two JSON files:

- **`node_metadata.json`** — tracks each node's hostname, role badge, purpose, services, and mounts.
- **`thresholds.json`** — defines warning/critical alert thresholds per metric (`ram_pct`, `disk_pct`, `temp_c`, `load_1m`, `gpu_pct`, `vram_pct`).

These are managed via the `update_topology_cfg` tool and consumed by the metrics router.

### Deployment

Ansible (`ai-master.yml`) handles full provisioning: system packages, user setup, venv creation, and systemd user service registration. The service runs under the `maynard` user account and is managed via `systemctl --user`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | The FastAPI server exposes REST endpoints that the browser and internal services call. |
| **CSS** | Cascading Style Sheets | Parsed by `web_parser.py` to extract custom properties and selectors for wiki indexing. |
| **DOM** | Document Object Model | The JS parser extracts DOM selectors to understand how front-end code interacts with the page. |
| **HTML** | HyperText Markup Language | Parsed for IDs, classes, and data attributes to build structural wiki metadata. |
| **LLM** | Large Language Model | The brain behind the runner — it plans tool calls and generates responses. |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline/PWA capabilities in the browser. |
| **RAG** | Retrieval-Augmented Generation | The pipeline that keeps Qdrant vectors in sync with wiki content so the LLM can retrieve relevant context. |
| **SPA** | Single Page Application | `index.html` serves as the SPA shell; all routing happens client-side. |
| **SQL** | Structured Query Language | Not used

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:06 PM EST.*
