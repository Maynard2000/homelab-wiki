# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Prompt length gate** — Prompts ≥ 601 characters are automatically escalated to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
4. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
5. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, `restart` route to CODE.
6. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` package exposes three core modules:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/delete file operations for agent tasks |
| `git_ops.py` | Clone, commit, push, branch management |
| `state_lock.py` | Prevent concurrent conflicting agent actions |

These modules are imported via `app/tools/__init__.py` and made available to the kanban runner's execution engine.

### Known Host Targets

The triage logic references these homelab hosts as routing signals:

| Host | Role |
|------|------|
| `ai-master` | Primary inference node |
| `z170n` | Compute worker |
| `agx-orin` | Edge AI (Jetson AGX) |
| `orin-nano` | Edge AI (Jetson Nano) |
| `pihole` | DNS/ad-blocking |
| `sandbox` | Testing environment |
| `appliance` | Dedicated appliance |
| `worker-01` | General worker |

## Deployment & Wiring

### Raphael Mapper Service (`orin-nano`)

Deployed via `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Service user | `raphael` (system, nologin) |

The playbook creates the system user, install directory, Python venv, and installs mapper dependencies.

### Raphael TTS Pipeline (`thinkpad-p53`)

Deployed via `deploy_raphael_tts_ubuntu.yml`:

| Setting | Value |
|---------|-------|
| Host | `thinkpad-p53` (default worker) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles the primary inference node, including systemd unit creation for the model serving layer.

### Router Triage Wiring

The triage module imports `ROUTER_URL` from `config.py`—this points to the local OpenAI-compatible inference endpoint (typically on `ai-master`). The endpoint must expose `/chat/completions` and serve `qwen2.5-3b-instruct`. No systemd unit is needed for triage itself; it's imported as a library by the dispatcher.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents/context before generating a response |
| **LLM** | Large Language Model — a neural network trained on text to generate/understand language |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **systemd** | Linux init system and service manager — controls how daemons start/stop |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Kanban** | A visual workflow system (like Trello) — here used to track AI agent task queues |
| **State Lock** | A mechanism preventing two agents from modifying the same resource simultaneously |
| **Tier** | A routing classification level (CHAT/CODE/STRATEGY) determining which model handles a request |
| **Waterfall** | A sequential series of checks where the first match wins |
| **`@mention`** | An explicit user override (e.g., `@32b`) that bypasses automatic classification |
| **Edge Hardware** | Low-power devices like Jetson Nano/AGX used for local inference |
| **`ROUTER_URL`** | Configuration variable pointing to the local inference API endpoint |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:10 AM EST.*
