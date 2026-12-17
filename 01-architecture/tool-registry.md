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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥ 601 chars | 32B+ model |

## Configuration & Components

### Router Triage Decision Flow

`router_triage.py` evaluates prompts through a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Length heuristic** — Prompts of 601 characters or more are immediately classified as STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
6. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; otherwise the default is CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution. Recent work includes `dom_verify.py` for domain verification tasks. The modules cover the full operational surface: file and git manipulation, root-cause analysis, trace inspection, replay gating, state locking, architecture decisions, contract enforcement, and heartbeat monitoring.

### Key Configuration

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Lightweight classifier |
| `max_tokens` | 6 | Minimal response for tier word |
| `temperature` | 0.0 | Deterministic classification |
| Timeout | 2.5 seconds | Edge-hardware latency budget |

## Deployment & Wiring

### Ansible Playbooks

The Raphael ecosystem deploys across multiple homelab nodes via dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | raphael-tts | — |
| `deploy_ai_master.yml` | Varies | ai-master | — |

**`deploy_mapper.yml`** provisions the Raphael AST Repo & Web Contract Mapper on `orin-nano`. It creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, builds a Python venv, and installs mapper dependencies. The service runs on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (defaults to `thinkpad-p53`). It installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation.

### Systemd & Ports

Services are managed as systemd units. The mapper service (`raphael-mapper`) runs under the dedicated `raphael` system user at `/opt/raphael-mapper` on port 8003. The TTS pipeline uses the `maynard` user (or `ansible_user` fallback) and installs to `/opt/raphael-tts`.

### Router Integration

The router triage module itself requires no dedicated deployment—it's imported directly by the dispatch layer. Its only runtime dependency is network access to the `ROUTER_URL` inference endpoint and the `config.py` module that defines it.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **CHAT** | Routing tier for simple conversational prompts; handled by the 3B model |
| **CODE** | Routing tier for single-file scripts, tool lookups, and operational commands; handled by the 14B model |
| **STRATEGY** | Routing tier for architecture, multi-file changes, and system planning; handled by 32B+ models |
| **LLM** | Large Language Model — the AI models that generate responses |
| **RAG** | Retrieval-Augmented Generation — fetching context from documents before generating answers |
| **RCA** | Root Cause Analysis — diagnosing the underlying cause of a problem |
| **TTS** | Text-to-Speech — converting text into spoken audio output |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Systemd** | Linux init system responsible for starting and managing services |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Kanban** | A visual task management system; here it refers to the task runner that executes AI tool calls |
| **Piper** | A fast, local neural TTS engine used for voice synthesis |
| **`@mention`** | A prefix in a prompt (e.g., `@

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:13 AM EST.*
