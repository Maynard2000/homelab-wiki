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

### Tool Harness & 4-Phase State Machine

The harness is the execution engine that runs AI-selected tools. It was recently refactored into a **4-phase state machine**:

1. **PLAN** — the LLM proposes which tool(s) to invoke and with what arguments.
2. **VALIDATE** — arguments are checked against the tool contract; safety invariants are enforced (e.g., `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`).
3. **EXECUTE** — the validated tool call is dispatched to the corresponding Python module in `tools/`.
4. **UPDATE_STATE** — results are captured, conversation state is updated, and the next turn is prepared.

This phase separation ensures no tool executes without passing validation, and mutating tools are explicitly gated.

### Tool Registry (`tools/`)

Each tool is a standalone Python module under `/home/maynard/lab-runner/tools/`. Tools follow a strict **Tool Contract** (`TOOL_CONTRACT.md`): they export a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. Examples from the registry:

- **`update_topology_cfg`** — adds/removes node services, mounts, or alert thresholds in the telemetry config (`node_metadata.json`, `thresholds.json`).
- **`sync_rag`** — synchronizes wiki content and OtterWiki pages into the RAG vector store (Qdrant), including deletion of removed document paths during incremental sync.

### Wiki Planner (`_wiki_planner.py`)

The wiki planner manages structured lesson and documentation generation. It watches key source files (`capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, `sync_rag.py`) and triggers regeneration of wiki pages when those files change. It also runs RAG queries to pull relevant context into generated pages.

### RAG Pipeline & Qdrant Sync

The Lab-Runner maintains a **Retrieval-Augmented Generation** pipeline. On every commit, `sync_rag` pushes updated documents into **Qdrant** (the vector database). Deleted document paths are sent during incremental sync to keep the index clean. When verified lessons match, `rag_search` runs inline to provide grounded context to the LLM.

### Web Parser (`web_parser.py`)

A utility module for parsing front-end assets. It uses:

- **BeautifulSoup** for HTML parsing (extracting IDs, classes, data-attributes, scripts, stylesheets)
- **tinycss2** for CSS parsing (extracting custom properties, selectors)
- **tree-sitter** with a JavaScript grammar for AST-level JS analysis (functions, DOM selectors, fetch calls)

This powers automated UI auditing and wiki generation from front-end code.

### Watchdog & Ticket System

A recent hardening pass added:

- **2-stage stall abort** — the watchdog detects hung tool executions and aborts in two stages (warning then kill).
- **Ticket dedup** — prevents duplicate tickets from being filed for the same issue.
- **Max-seq IDs** — ensures ticket IDs use sequential numbering with a maximum bound.
- **Secret redaction** — sensitive values (API keys, tokens) are stripped from logs and ticket bodies.

---

## How It's Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) provisions the user, installs system packages, clones the repo, and creates the Python venv.
2. **Systemd user service** manages the process lifecycle — start, restart, and health monitoring.
3. **Git commits** trigger `sync_rag`, which pushes updated wiki/OtterWiki content into Qdrant.

### Data Flow

- User interacts with the **Raphael SPA** on port `8090`.
- `web.py` receives requests and routes them to the appropriate router.
- The **harness** receives tool-execution requests, runs the 4-phase state machine, and dispatches to tool modules.
- Tool results flow back through `UPDATE_STATE` into the conversation context.
- **RAG search** queries Qdrant for relevant documents, injecting grounded context into LLM prompts.
- **Telemetry config** (`telemetry_cfg/`) stores node metadata and alert thresholds, updated via tools like `update_topology_cfg`.

### Key Ports & Paths

- **Port 8090** — Raphael web interface and API
- **`/home/maynard/lab-runner/`** — application root
- **`/home/maynard/lab-runner/tools/`** — tool modules
- **`/home/maynard/lab-runner/telemetry_cfg/`** — `node_metadata.json`, `thresholds.json`
- **`~/.config/systemd/user/`** — systemd unit files

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SPA** | Single-Page Application | The Raphael UI loads once and updates dynamically — no full page reloads. |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline caching and installability. |
| **RAG** | Retrieval-Augmented Generation | Grounds LLM responses in real wiki/docs by querying Qdrant before generation. |
| **AST** | Abstract Syntax Tree | Tree-sitter parses JS into an AST so the system can analyze code structure without executing it. |
| **API** | Application Programming Interface | The HTTP endpoints (`/api/threads`, etc.) that the front-end and external systems call. |
| **LLM** | Large Language Model | The AI model that plans tool calls and generates responses. |
| **VM** | Virtual Machine | The homelab nodes that Lab-Runner monitors and manages via tools. |
| **KV-cache** | Key-Value Cache | Caches computed attention keys/values during LLM inference to speed up multi-turn conversations. |
| **MoE** | Mixture of Experts | An LLM architecture where only a subset of model parameters activate per token — relevant to routing decisions. |
| **TTL** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:26 AM EST.*
