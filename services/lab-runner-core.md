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
- **`metrics_router`** — exposes internal metrics; a background task collects them

### Harness & 4-Phase State Machine (`runner.py`)

The harness is the brain that decides *what* to do and *how* to do it. Recent refactoring extracted a clean **4-phase state machine**:

1. **PLAN** — the LLM proposes a set of tool calls based on the user's request.
2. **VALIDATE** — each proposed tool call is checked against the `TOOL SAFETY INVARIANT`, which is synced with `harness_policy.MUTATING_TOOLS`. This gate prevents unsafe or unauthorized mutations.
3. **EXECUTE** — validated tool calls are dispatched to the corresponding Python modules in `tools/`.
4. **UPDATE_STATE** — results are collected, conversation state is persisted, and the next turn is prepared.

This separation ensures that no tool executes without passing through the safety gate, and that state transitions are deterministic.

### Tool Registry (`tools/`)

Each tool is a standalone Python module in `/home/maynard/lab-runner/tools/`. The registry is surfaced via `router_triage.py` and documented in `TOOL_CONTRACT.md`. Tools follow a strict contract: they export a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function.

Key tools visible in the current codebase:

- **`update_topology_cfg.py`** — manages node metadata (role badges, purpose, services, mounts) and alert thresholds (RAM %, disk %, temp °C, load, GPU/VRAM %). Writes to `~/lab-runner/telemetry_cfg/node_metadata.json` and `thresholds.json`.
- **`sync_rag.py`** — synchronizes wiki content (including OtterWiki) into the RAG vector store (Qdrant). Handles incremental sync by sending deleted document paths so stale vectors are pruned. Runs on every commit.

### Wiki Planner (`_wiki_planner.py`)

This module defines structured wiki lesson plans. Each plan has a **slug**, **title**, **rag_query** (to pull relevant context), a list of **files** to read, and a **watch** list of files that trigger regeneration. The planner watches core files like `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` for changes.

### Web Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript from the frontend. It uses:

- **BeautifulSoup** for HTML parsing (extracting IDs, classes, data attributes, script/link tags)
- **tinycss2** for CSS parsing (extracting custom properties, class/ID selectors)
- **tree-sitter** with the JavaScript grammar for JS parsing (extracting functions, DOM references, fetch calls)

This powers the UI version tracking and ensures the frontend stays in sync with backend expectations.

### Watchdog & Ticket System

Recent hardening added a **2-stage stall abort** mechanism to the watchdog, along with **ticket deduplication**, **max-sequence IDs**, and **secret redaction** to prevent sensitive data from leaking into tickets or logs.

---

## How It's Wired Together

### Data Flow

```
User Browser → FastAPI (:8090) → runner.py (4-phase harness)
                                      ↓
                                 VALIDATE (capability_gate)
                                      ↓
                                 tools/*.py (execute)
                                      ↓
                                 sync_rag.py → Qdrant (vector DB)
                                      ↓
                                 telemetry_cfg/*.json (topology state)
```

### Key File Relationships

| File | Role |
|------|------|
| `web.py` | FastAPI entry point, mounts routers |
| `runner.py` | Harness state machine (PLAN→EXECUTE) |
| `capability_gate.py` | Safety validation gate |
| `router_triage.py` | Tool registry & routing |
| `history_budget.py` | Conversation context windowing |
| `tools/sync_rag.py` | RAG vector sync to Qdrant |
| `tools/update_topology_cfg.py` | Node metadata & thresholds |
| `_wiki_planner.py` | Wiki lesson plan definitions |
| `web_parser.py` | Frontend static analysis |
| `TOOL_CONTRACT.md` | Tool authoring rules |

### Deployment

- **Provisioning:** Ansible playbook `ai-master.yml` installs system packages, creates the venv, and deploys the app directory.
- **Runtime:** A systemd user service keeps the FastAPI process alive on port 8090.
- **CI/CD:** Git commits trigger `sync_rag.py` to keep the Qdrant vector store current. Deleted document paths are sent during incremental sync to prune stale embeddings.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SPA** | Single-Page Application | The Raphael UI (`index.html`) is an SPA served by FastAPI — no full page reloads. |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline/PWA capabilities. |
| **RAG** | Retrieval-Augmented Generation | `sync_rag.py` keeps the vector store fresh so the LLM can retrieve accurate wiki context. |
| **API** | Application Programming Interface | FastAPI exposes REST endpoints for chat, threads, metrics, and tool harness. |
| **LLM** | Large Language Model | The core AI model that plans tool calls and generates responses. |
| **CI/CD** | Continuous Integration / Continuous Deployment | Git commits trigger automated RAG sync, keeping knowledge current. |
| **JSON** | JavaScript Object Notation | Used for topology config (`node_metadata.json`, `thresholds.json`) and API payloads. |
| **DOM** | Document Object Model | `web_parser.py` extracts DOM IDs/selectors from JS to track frontend structure. |
| **CSS** | Cascading Style Sheets | Parsed via tinycss2 to extract custom properties and selectors for UI versioning. |
| **AST** | Abstract Syntax Tree | tree-sitter builds an AST of JavaScript to extract functions and fetch calls. |
| **KV** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:27 PM EST.*
