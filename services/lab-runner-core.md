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
- **`metrics_router`** — exposes internal metrics; a background task collects telemetry

### Runner Engine (`runner.py`)

The runner is the AI orchestration brain. It receives user messages, routes them through the LLM, and decides which tools to invoke. It manages conversation history, applies a **history budget** (via `history_budget.py`) to keep context windows manageable, and coordinates with the tool harness for execution.

### Tool Harness & 4-Phase State Machine

Recent refactoring extracted a formal **4-phase state machine** governing all tool execution:

1. **PLAN** — The LLM proposes which tool(s) to call and with what arguments.
2. **VALIDATE** — Arguments are checked against the tool contract (`TOOL_CONTRACT.md`); safety invariants are enforced. A **tool safety invariant** is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.
3. **EXECUTE** — The validated tool call runs in the `tools/` directory.
4. **UPDATE_STATE** — Results are captured, state is updated, and the LLM receives the output for the next turn.

This state machine prevents runaway tool chains and ensures every mutation is explicitly authorized.

### Tool Registry (`tools/`)

Each tool is a standalone Python module in `/home/maynard/lab-runner/tools/`. The registry is introspected at runtime via `router_triage.py`, which builds a tool table for the LLM. Key tools include:

- **`update_topology_cfg.py`** — Manages node metadata, services, mounts, and alert thresholds. Writes to `~/lab-runner/telemetry_cfg/node_metadata.json` and `thresholds.json`.
- **`sync_rag.py`** — Synchronizes wiki content and OtterWiki pages into the **Qdrant** vector database. On every commit, it sends deleted document paths for incremental sync, keeping the RAG index current.
- **`_wiki_planner.py`** — Plans wiki generation by watching key source files (`web.py`, `runner.py`, `sync_rag.py`, `capability_gate.py`, `router_triage.py`, `history_budget.py`) and issuing RAG queries to gather context for each wiki section.

### Web Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript from the lab's frontend assets. It uses:

- **BeautifulSoup** for HTML parsing (extracting IDs, classes, data-attributes, scripts, stylesheets)
- **tinycss2** for CSS parsing (extracting custom properties, class/ID selectors)
- **tree-sitter** with the JavaScript grammar for AST-level JS analysis (functions, DOM selectors, fetch calls)

This powers the UI version tracking and helps detect frontend changes that may need wiki updates.

### Watchdog & Ticket System

Recent hardening added a **2-stage stall abort** mechanism to the watchdog. If the runner stalls during tool execution, it escalates through two abort stages before giving up. The ticket system now includes **ticket deduplication**, **max-sequence IDs**, and **secret redaction** to prevent sensitive data from leaking into tickets.

---

## How It's Wired Together

### Deployment Flow

```
Ansible playbook (ai-master.yml)
  → installs system packages
  → creates Python venv
  → deploys lab-runner/ directory
  → configures systemd user service
  → service starts on login/boot
```

### Data Flow

```
User → FastAPI (port 8090) → runner.py → LLM API
                                          ↓
                                    Tool Harness (4-phase)
                                          ↓
                                    tools/*.py execution
                                          ↓
                                    Results → LLM → Response → User
```

### RAG Sync Pipeline

```
Git commit → sync_rag.py triggered
  → deleted paths sent for cleanup
  → OtterWiki + wiki pages chunked
  → vectors upserted into Qdrant
  → rag_search available for next query
```

### Key File Relationships

| File | Role |
|------|------|
| `web.py` | FastAPI entry point, port 8090 |
| `runner.py` | AI orchestration loop |
| `router_triage.py` | Tool registry & routing |
| `history_budget.py` | Context window management |
| `capability_gate.py` | Permission/capability checks |
| `sync_rag.py` | Vector DB synchronization |
| `web_parser.py` | Frontend static analysis |
| `TOOL_CONTRACT.md` | Tool authoring rules |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | The FastAPI server exposes REST endpoints for the chat UI and internal services |
| **AST** | Abstract Syntax Tree | `web_parser.py` uses tree-sitter to build ASTs of JavaScript for deep code analysis |
| **CSS** | Cascading Style Sheets | Parsed via tinycss2 to track custom properties and selectors across UI versions |
| **DOM** | Document Object Model | The JS parser extracts DOM selectors to understand frontend structure |
| **FastAPI** | — (framework name) | Modern Python web framework used for the Raphael server; provides async routing and auto-docs |
| **HTML** | HyperText Markup Language | Parsed by BeautifulSoup to extract element IDs, classes, and script references |
| **LLM** | Large Language Model | The AI model that powers Raphael's reasoning and tool-calling decisions |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline/PWA capabilities in the browser |
| **Qdrant** | — (vector DB name) | Stores document embeddings for RAG retrieval; synced on every commit |
| **RAG** | Retrieval-Augmented Generation | Lets the LLM search indexed wiki/docs before answering, improving accuracy |
| **REST** | Representational State Transfer | The API design pattern used by FastAPI endpoints |
| **SPA** | Single Page Application | The `index.html` frontend loads as a SPA without full page reloads |
| **Systemd** | — (init system name) | Manages the Lab-Runner as a

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:54 AM EST.*
