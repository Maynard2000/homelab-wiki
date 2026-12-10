# Lab-Runner Core Engine

## Overview

The **Lab-Runner** is the AI control-plane application running on `ai-master`. It serves as the orchestration layer for the homelab's AI capabilities — handling LLM routing, tool execution, multimodal pipelines (STT, TTS, vision, voice conversion), and the Raphael wiki/chat interface. It runs as a Python application under a systemd user service, deployed and managed via Ansible.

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

A dedicated Python virtual environment is created inside the runner directory, and the application dependencies are installed into it.

---

## Core Components (Plain English)

### Web Server & API (`web.py` / FastAPI)

The main entry point is a **FastAPI** application serving on port **8090**. It exposes the Raphael chat interface, wiki pages, and internal APIs for the AI orchestration layer.

### Static Frontend (`static/`)

The browser-facing UI lives in `static/` and includes:

- **`app.js`** — Main client-side logic (chat, tab navigation, topology modal, multimodal controls)
- **`topology_modal.js` / `topology_modal.css`** — Dynamic topology visualization modal (recently updated)
- **`openers/`** — Static assets for file/media openers

### Parser & Code Intelligence (`web_parser.py`)

A multi-language parser module providing deep code analysis:

- **HTML parsing** — Extracts IDs, classes, data-attributes, script/style references via BeautifulSoup
- **CSS parsing** — Extracts CSS variables, class/ID selectors via `tinycss2`
- **JavaScript parsing** — Full AST analysis via `tree-sitter` (functions, DOM selectors, fetch calls)

This powers the "scout and surgery" workflow — giving the AI structural understanding of any frontend codebase before making edits.

### Multimodal Pipeline (`multimodal.py`)

Handles audio and vision processing:

- **STT** (Speech-to-Text) — Configured via `STT_URL`
- **TTS** (Text-to-Speech) — Configured via `TTS_URL`
- **Vision** — Configured via `VISION_URL`
- **RVC Voice Conversion** — Sends TTS output to an RVC server at `192.168.1.103:8890` for voice cloning/conversion via multipart form upload

### Harness Proxy (`harness_proxy.py`)

Recently modified. Acts as the tool-execution harness — managing how the AI's tool calls are parsed, validated, and executed. Recent commit caps consecutive tool parse/lint errors at **2 retries** to prevent runaway loops.

### KV Cache & Telemetry

- **`kv_lifecycle_routes.py`** — Manages the 4-zone KV cache architecture (recently added) with thread lifecycle management
- **`metrics_ring.py`** — Ring-buffer metrics collection for the Metrics tab
- **`telemetry_payload.py`** — Constructs telemetry payloads for monitoring

### Orchestrator

The orchestrator (referenced in commits) implements:

- **4-zone KV cache architecture** — Segmented key-value context management
- **Thread lifecycle** — Managing conversation threads
- **Context-aware `create_tool` gate** — Deciding when tools can be created/invoked based on context
- **Dynamic LLM nodes** — Mode-aware Auto routing across available models
- **Node override** — Manual model selection per session

---

## How It's Wired Together

### Deployment Flow

1. **Ansible** (`ai-master.yml`) provisions packages, directories, and the Python venv
2. **Systemd user service** manages the FastAPI process lifecycle
3. The app listens on **port 8090**

### Data Flow

```
Browser → :8090 (FastAPI)
  ├── /static/* → app.js, topology_modal.js/css
  ├── /api/chat → Orchestrator → LLM (dynamic routing)
  ├── /api/tools → harness_proxy.py → tool execution
  ├── /api/multimodal → STT/TTS/Vision/RVC
  │     └── RVC → 192.168.1.103:8890/convert
  ├── /api/metrics → metrics_ring.py
  └── /api/kv-cache → kv_lifecycle_routes.py (4-zone)
```

### Key Ports

| Service | Port |
|---------|------|
| Raphael (FastAPI) | `8090` |
| RVC Voice Convert | `8890` |

### Recent Architecture Additions

- **Dedicated Profile/Machines tabs** — UI separation for node management
- **Agent/Brainstorm/Raw themes** — Multiple interaction modes
- **Chat/Machines/Metrics tabs** — Tabbed interface for different functions
- **Mode-aware Auto routing** — Intelligent model selection based on task type

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:58 PM EST.*
