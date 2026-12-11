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
- **`metrics_router`** — exposes internal metrics; a background task collects them periodically

### Harness & 4-Phase State Machine (`runner.py`)

The harness is the brain that executes AI-driven tool calls. It was recently refactored into a **4-phase state machine**:

1. **PLAN** — the LLM proposes which tool(s) to invoke and with what arguments.
2. **VALIDATE** — arguments are checked against the tool contract; safety invariants are enforced (e.g., `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`).
3. **EXECUTE** — the validated tool call runs in the `tools/` directory.
4. **UPDATE_STATE** — results are persisted, conversation state advances, and the next turn is prepared.

This state machine ensures no tool executes without passing validation, and mutating tools are explicitly gated.

### Tool Registry (`tools/`)

Each tool is a standalone Python module in `/home/maynard/lab-runner/tools/`. Tools follow a strict contract defined in `TOOL_CONTRACT.md`: valid Python only, with a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. The registry is introspected at runtime via `router_triage.py` to build a live tool table.

Key tools include:

- **`update_topology_cfg.py`** — manages node metadata (services, mounts, alert thresholds) in `telemetry_cfg/`. Writes to `node_metadata.json` and `thresholds.json`.
- **`sync_rag.py`** — synchronizes wiki content into the RAG vector store (Qdrant). Now includes OtterWiki and sends deleted document paths during incremental syncs.

### Wiki Planner (`_wiki_planner.py`)

Generates and maintains wiki pages by querying RAG for relevant context. It watches key source files (`web.py`, `runner.py`, `capability_gate.py`, `router_triage.py`, `history_budget.py`, `sync_rag.py`) and regenerates pages when they change. Each wiki entry defines a slug, title, RAG query, source files, and watch paths.

### Web Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript from the frontend. It uses:

- **BeautifulSoup** for HTML parsing (extracting IDs, classes, data attributes, scripts, stylesheets)
- **tinycss2** for CSS parsing (extracting custom properties, class/ID selectors)
- **tree-sitter** with the JavaScript grammar for JS AST analysis (functions, DOM selectors, fetch calls)

This powers the UI version tracking and ensures the frontend stays in sync with backend expectations.

### Watchdog & Ticket System

Recent hardening added a **2-stage stall abort** mechanism and a ticket deduplication system with max-sequence IDs and secret redaction. The watchdog monitors for hung tool executions and can abort stalled operations, while the ticket system tracks issues without creating duplicates.

---

## How It's Wired Together

### Data Flow

```
User Browser → FastAPI (:8090) → runner.py (4-phase state machine)
                                        ↓
                                  tools/*.py (execution)
                                        ↓
                                  sync_rag.py → Qdrant (vector store)
```

### Key Ports & Services

| Service | Port / Path |
|---------|-------------|
| Raphael Web UI | `:8090` |
| Telemetry config | `~/lab-runner/telemetry_cfg/` |
| Tool modules | `~/lab-runner/tools/` |

### Deployment Pipeline

1. **Ansible** (`ai-master.yml`) provisions the user, venv, and systemd unit.
2. **Git commits** trigger `sync_rag.py` to update the Qdrant vector store with new wiki content.
3. **Systemd user service** keeps `web.py` alive; restarts on failure.
4. **Wiki planner** watches source files and regenerates documentation pages on change.

### RAG Sync Flow

- On every commit, `sync_rag.py` indexes wiki pages into **Qdrant**.
- Incremental syncs now send **deleted document paths** so stale vectors are pruned.
- **OtterWiki** is included in the sync scope.
- When verified lessons match, `rag_search` runs inline for faster responses.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SPA** | Single-Page Application | The Raphael UI loads once and updates dynamically without full page reloads |
| **PWA** | Progressive Web App | Service worker (`sw.js`) enables offline caching and install-to-home-screen |
| **API** | Application Programming Interface | The HTTP endpoints that expose Lab-Runner's capabilities to clients |
| **RAG** | Retrieval-Augmented Generation | Lets the LLM pull relevant wiki/docs from Qdrant before answering, reducing hallucinations |
| **AST** | Abstract Syntax Tree | Tree-sitter parses JS into an AST so the system can analyze frontend code structure |
| **KV** | Key-Value | Used in LLM inference caching; also relevant to telemetry config storage |
| **LLM** | Large Language Model | The AI model that powers planning and tool selection in the harness |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire Lab-Runner setup declaratively |
| **SPA** | Single-Page Application | Frontend architecture served by FastAPI |
| **TTL** | Time-To-Live | Relevant to cache expiry and session management in the web layer |
| **OOM** | Out-Of-Memory | The watchdog and stall-abort system helps prevent runaway processes from exhausting memory |
| **MoE** | Mixture of Experts | An LLM architecture pattern; relevant if routing between specialized models |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Multimodal pipeline components for voice interaction |

**Key Concepts:**

- **4-Phase State Machine** — A design pattern where every action goes through Plan → Validate → Execute → Update, preventing unsafe or malformed tool calls from

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:14 PM EST.*
