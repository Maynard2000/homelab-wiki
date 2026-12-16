# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer that classifies, routes, and executes every incoming prompt across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring each request lands on the appropriate model or toolchain without manual intervention.

Two cooperating subsystems make this work:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), contract operations (`contract_ops.py`), and heartbeat operations (`heartbeat_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The routing side is intentionally minimal—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt heuristic** — Prompts ≤4 words with no known host/file targets default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` with a strict system prompt requesting a single-word classification. Timeout is 2.5 seconds.
6. **Final fallback** — If the LLM call fails, strategy triggers are re-checked; otherwise the prompt defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL` and communicates via a standard OpenAI-compatible `/chat/completions` endpoint. Key parameters:

- **Model**: `qwen2.5-3b-instruct` (local, lightweight)
- **Max tokens**: 6 (only needs one word)
- **Temperature**: 0.0 (deterministic classification)
- **Prompt truncation**: Input capped at 500 characters for the LLM call
- **Timeout**: 2.5 seconds via `urllib`

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. These cover the full operational surface: file CRUD, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture planning, contract management, and heartbeat monitoring.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

The **Raphael AST Mapper** runs under a dedicated system user `raphael` with its own virtual environment at `/opt/raphael-mapper`. The **TTS Server** uses Piper with the `en_US-amy-medium` voice model, installed at `/opt/raphael-tts` with dependencies including `ffmpeg`, `yt-dlp`, and `espeak-ng`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `deploy_mapper.yml` | `orin-nano` | AST Repo & Web Contract Mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | TTS Server & Pipeline |
| `deploy_ai_master.yml` | (varies) | AI Master systemd unit |

### Mapper Deployment (`deploy_mapper.yml`)

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Steps**: Create system user → create install dir → create Python venv → install dependencies → deploy systemd unit

### TTS Deployment (`deploy_raphael_tts_ubuntu.yml`)

- **User**: `maynard` (or `ansible_user` variable)
- **Directories**: `/opt/raphael-tts`, `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded via base64-encoded HuggingFace URLs)
- **System deps**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies the unit file to the target host. Each Raphael service runs under its own dedicated user with minimal privileges.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| AST Mapper | 8003 | HTTP |
| TTS Server | default | HTTP |
| Router inference | (from `ROUTER_URL`) | HTTP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental reason for a fault. |
| **LLM** | Large Language Model — AI model capable of understanding and generating text. |
| **CRUD** | Create, Read, Update, Delete — basic operations for persistent data. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web. |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format used for API payloads. |
| **venv** | Python Virtual Environment — an isolated Python environment for dependency management. |
| **systemd** | Linux init system and service manager that handles unit lifecycle. |
| **Ansible** | Automation tool for configuration management and application deployment. |
| **Kanban** | Visual workflow management method; here refers to the task-runner framework. |
| **Triage** | Classification/routing process — assigning items to the correct handler. |
| **Guardrails** | Constraints and rules that prevent AI agents from taking unauthorized actions. |
| **Piper** | A fast, local neural TTS system used for voice synthesis. |
| **Orin Nano** | NVIDIA edge AI development board used as a

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:38 AM EST.*
