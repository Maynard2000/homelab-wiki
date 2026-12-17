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
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to the `ROUTER_URL` endpoint using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the model call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture operations |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat/health ops |

### Guardrails

- **No external HTTP calls** from triage—only `urllib` to the local inference endpoint.
- **Timeout cap** of 2.5 seconds on the fallback model call prevents blocking.
- **Deterministic fallback**—if the model is unreachable, the function never crashes; it falls through to a keyword re-check and defaults to CODE.
- **Prompt truncation** at 500 characters keeps inference cost bounded.

## Deployment & Wiring

### Deploy Playbooks

Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Port |
|----------|-------------|------|
| `deploy_mapper.yml` | `orin-nano` | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — |
| `deploy_ai_master.yml` | (master node) | — |

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via `deploy_mapper.yml`:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory**: `/opt/raphael-mapper`
- **Virtual environment**: Python 3 venv at `/opt/raphael-mapper/venv`
- **Service port**: `8003`
- **Systemd unit**: Managed via `ansible.builtin.copy` to the systemd unit path

### Raphael TTS Server

Deployed on Ubuntu compute nodes (default: `thinkpad-p53`) via `deploy_raphael_tts_ubuntu.yml`:

- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Install directories**: `/opt/raphael-tts` (TTS server), `/opt/piper` (Piper engine)
- **Voice model**: `en_US-amy-medium` (ONNX format, downloaded from Hugging Face)
- **User**: Runs as `ansible_user` (default: `maynard`)

### AI Master Deployment

`deploy_ai_master.yml` handles the core AI master node deployment, including systemd unit creation for the primary inference and orchestration service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RCA** | Root-Cause Analysis — systematic identification of the underlying cause of a problem |
| **RAG Knowledge Hits** | Documents retrieved from the knowledge base that are relevant to the current query |
| **Kanban** | A workflow management method using visual boards to track work items through stages |
| **Systemd** | The init system and service manager used on most modern Linux distributions |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Piper** | A fast, local

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:34 PM EST.*
