# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` trigger STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword scan** — Terms like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` trigger CODE.
6. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key design choices:
- **No external dependencies** — Uses only `json` and `urllib.request` from the standard library.
- **Timeout guard** — The HTTP request has a 2.5-second timeout; failures silently fall through to the hard fallback.
- **Prompt truncation** — User prompts are capped at 500 characters in the LLM payload to control token usage.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` maps to a specific operational domain:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/edit |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace/log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture ops |
| `contract_ops.py` | Contract ops |

### Deployment Targets

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd-managed service:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory**: `/opt/raphael-mapper`
- **Service name**: `raphael-mapper`
- **Port**: `8003`
- **Runtime**: Python virtual environment at `/opt/raphael-mapper/venv`

The playbook creates the system user, install directory, venv, and installs Python dependencies before wiring the systemd unit.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (ONNX format)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

Voice model files are fetched from Hugging Face via base64-encoded URLs and placed into the Piper directory.

### AI Master Deployment (`deploy_ai_master.yml`)

Handles systemd unit creation for the core AI master service, copying unit files to the appropriate systemd path and enabling the service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structural representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, used here for TTS voice models. |
| **RCA** | Root-Cause Analysis — the practice of identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **venv** | Python Virtual Environment — an isolated Python runtime to avoid dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Kanban** | A workflow management method; here refers to the task-runner module suite that executes AI-directed operations. |
| **Guardrails** | Safety constraints that prevent misrouted or unsafe actions by constraining which tools and models handle each request. |
| **Tier** | A routing classification level (CHAT, CODE,

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:01 AM EST.*
