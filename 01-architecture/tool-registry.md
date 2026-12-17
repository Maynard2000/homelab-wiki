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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the strategy triggers are re-checked; if matched, STRATEGY is returned, otherwise CODE is the default.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. Key parameters:

- **Timeout**: 2.5 seconds on the `urllib` request.
- **Max tokens**: 6 (just enough for a single tier word).
- **Temperature**: 0.0 for deterministic classification.
- **Prompt truncation**: Input is capped at 500 characters before sending to the LLM.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module. The registry maps tool names to these modules so the AI agent can invoke them after routing. Tools cover the full operational surface: file CRUD, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture decisions, contract management, and heartbeat monitoring.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |

The **Raphael AST Mapper** (`deploy_mapper.yml`) installs to `/opt/raphael-mapper` under a dedicated `raphael` system user with a Python venv. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) installs to `/opt/raphael-tts` with Piper voice synthesis using the `en_US-amy-medium` model, requiring system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target Host | Key Details |
|----------|-------------|-------------|
| `deploy_mapper.yml` | `orin-nano` | Port 8003, user `raphael` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS, amy voice |
| `deploy_ai_master.yml` | (varies) | Systemd unit deploy |

### Systemd Integration

Services are managed via systemd units. The `deploy_ai_master.yml` playbook copies and enables the systemd unit file. The Raphael Mapper runs as the `raphael` system user (shell: `/usr/sbin/nologin`, no home directory) for security isolation.

### Port Assignments

- **8003** — Raphael AST Repo & Web Contract Mapper on `orin-nano`.
- The TTS server port is not explicitly defined in the playbook variables but is served from `/opt/raphael-tts`.

### Guardrails Summary

The registry enforces guardrails at multiple levels:

- **Routing guardrails**: Tier classification prevents low-complexity prompts from consuming expensive model resources.
- **Tool guardrails**: Replay gating (`replay_gate.py`) and state locking (`state_lock.py`) prevent duplicate or conflicting operations.
- **Contract guardrails**: `contract_ops.py` and `dom_verify.py` ensure operations conform to expected schemas and domain rules.
- **Heartbeat guardrails**: `heartbeat_ops.py` monitors service health and triggers alerts on failures.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **CRUD** | Create, Read, Update, Delete — basic data operations |
| **LLM** | Large Language Model — the AI model that generates responses |
| **RAG** | Retrieval-Augmented Generation — fetching context before generating answers |
| **TTS** | Text-to-Speech — converting text into spoken audio |
| **Triage** | Rapid classification/routing of incoming requests to the right handler |
| **Kanban** | A workflow management method using visual boards and tool modules |
| **Systemd** | Linux init system that manages services, their startup, and monitoring |
| **Venv** | Python virtual environment — an isolated Python package space |
| **Piper** | A fast, local neural TTS engine used for voice synthesis |
| **Guardrails** | Safety constraints that prevent AI agents from taking unintended actions |
| **Replay Gating** | A mechanism that prevents the same operation from executing twice |
| **State Locking** | Ensures only one

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:57 PM EST.*
