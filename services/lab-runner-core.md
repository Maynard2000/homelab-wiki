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

### Harness & 4-Phase State Machine

The harness is the execution brain. Recent refactoring extracted a clean **4-phase state machine**:

1. **PLAN** — the LLM proposes which tools to call and with what arguments.
2. **VALIDATE** — arguments are checked against the tool contract; safety invariants are enforced. A `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.
3. **EXECUTE** — validated tool calls are dispatched to the appropriate tool module.
4. **UPDATE_STATE** — results are persisted, conversation state is advanced, and the next turn is prepared.

This separation makes the harness auditable and prevents partial or unsafe executions.

### Tool Registry & Individual Tools

Tools live in `/home/maynard/lab-runner/tools/`. Each tool is a standalone Python module following the **Tool Contract** (`TOOL_CONTRACT.md`): valid Python only, a `TOOL_NAME` constant, a `TOOL_DESC` string, and a `run()` function. Key tools include:

- **`update_topology_cfg`** — manages node metadata (role badges, purpose, services, mounts) and alert thresholds (RAM %, disk %, temperature, load, GPU/VRAM %). Writes to `~/lab-runner/telemetry_cfg/node_metadata.json` and `thresholds.json`.
- **`sync_rag`** — synchronizes wiki content into the RAG vector store. Now includes **OtterWiki** pages and sends **deleted document paths** during incremental syncs to keep the vector store clean.
- **`router_triage.py`** — the tool registry index; used by the wiki planner to generate documentation pages.

### Watchdog & Ticket System

Recent hardening added a **2-stage stall abort** mechanism: if a tool execution stalls, the watchdog first attempts a soft abort, then escalates to a hard kill. Ticket deduplication prevents duplicate alerts, and **max-seq IDs** ensure monotonic ticket numbering. **Secret redaction** strips sensitive values from logs and ticket bodies.

### Wiki Planner (`_wiki_planner.py`)

An automated system that generates and maintains wiki pages. It defines page specs with a `slug`, `title`, `rag_query` for context retrieval, a list of source `files` to read, and `watch` paths that trigger regeneration on change. It watches core files like `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`.

### Web Parser (`web_parser.py`)

A static analysis module that parses HTML, CSS, and JavaScript source files using **BeautifulSoup**, **tinycss2**, and **tree-sitter** (with a JavaScript grammar). It extracts:

- HTML: element IDs, CSS classes, `data-*` attributes, script/link references
- CSS: custom properties (`--vars`), class selectors, ID selectors
- JS: function declarations, DOM ID references, `fetch()` calls

This powers automated UI auditing and ensures the frontend stays consistent with backend APIs.

### RAG Pipeline

The **Retrieval-Augmented Generation** pipeline keeps the vector store (Qdrant) in sync with the wiki. On every commit, `sync_rag` runs and updates Qdrant. Deleted document paths are now sent during incremental syncs. When verified lessons match, `rag_search` is kept inline for faster response.

---

## How It's Wired Together

```
User Browser ──:8090──▶ FastAPI (web.py)
                          │
                          ├──▶ /api/threads (conversation state)
                          ├──▶ harness_router ──▶ 4-Phase State Machine
                          │                          │
                          │                          ├──▶ tools/*.py (run())
                          │                          ├──▶ watchdog (stall abort)
                          │                          └──▶ ticket system (dedup, redact)
                          │
                          ├──▶ metrics_router (background collector)
                          ├──▶ profile_router
                          └──▶ ui_version_router

sync_rag ──▶ Qdrant (vector DB)
_wiki_planner ──▶ watches source files ──▶ regenerates wiki pages
web_parser.py ──▶ static analysis of HTML/CSS/JS
```

**Deployment flow:** Ansible playbook `ai-master.yml` → provisions user, venv, packages → copies lab-runner code → installs systemd user service → service starts on boot.

**Data flow:** User messages hit FastAPI → harness plans tool calls → tools execute against the homelab (SSH, Ansible, Docker, telemetry) → results flow back through the state machine → response is streamed to the browser. RAG sync runs on every git commit to keep knowledge current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|------|---------|---------------------|
| **SPA** | Single-Page Application | The Raphael UI loads once and updates dynamically without full page reloads. |
| **PWA** | Progressive Web App | The service worker (`sw.js`) enables offline caching and install-to-home-screen. |
| **RAG** | Retrieval-Augmented Generation | Lets the LLM pull in fresh wiki/knowledge context before answering, reducing hallucinations. |
| **LLM** | Large Language Model | The AI model powering Raphael's reasoning and tool-use decisions. |
| **API** | Application Programming Interface | The HTTP endpoints FastAPI exposes for the frontend and internal services. |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire server setup declaratively — no manual SSH config. |
| **PXE** | Preboot Execution Environment | (Referenced in broader homelab context) Network boot protocol for provisioning bare-metal nodes. |
| **KV-cache** | Key-Value Cache | Caches LLM attention key/value pairs to speed up repeated inference on long conversations. |
| **MoE** | Mixture of Experts | An LLM architecture where only a subset of "expert" sub-networks activate per token, improving efficiency. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech | Multimodal pipeline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:38 AM EST.*
