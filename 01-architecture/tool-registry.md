# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

### Triage Decision Flow

The `classify_tier()` function follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword scan** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |

### Guardrail Principles

- **Single-tier assignment** — Every prompt maps to exactly one tier; no multi-tier fan-out at triage time.
- **Deterministic overrides** — `@mention` tags and keyword triggers are evaluated before any model call, ensuring predictable routing.
- **Fail-safe defaults** — If the LLM fallback fails, the system defaults to CODE (the most operationally safe tier for ambiguous requests).
- **Minimal dependencies** — Only `json` and `urllib.request` are used; no third-party packages required on the triage path.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem is deployed across multiple nodes using Ansible playbooks from the `homelab-iac` repository.

| Playbook | Target Host | Service | Port |
|----------|------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as a systemd service named `raphael-mapper` on port **8003**.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS (Text-to-Speech) Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with the `en_US-amy-medium` voice model.
- Installs to `/opt/raphael-tts` with a separate `/opt/piper` directory for the voice engine.
- Uses the `maynard` user (or `ansible_user` variable) for ownership.

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file copied to the target node. This is the primary orchestration service that consumes triage results and dispatches work to the appropriate model backend.

### Port & Network Summary

| Service | Host | Port |
|---------|------|------|
| raphael-mapper | `orin-nano` | 8003 |
| ai-master | (configurable) | (configurable) |
| raphael-tts | `thinkpad-p53` | (default) |

All services run under dedicated system users with restricted shells, installed under `/opt/`, and managed via systemd units deployed through Ansible.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of faults |
| **TTS** | Text-to-Speech — technology converting written text into spoken audio |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **DNS** | Domain Name System — internet service translating domain names to IP addresses |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **API** | Application Programming Interface — defined way for software components to communicate |
| **Triage** | Classification/routing process that determines how a request should be handled |
| **Guardrail** | Constraint or rule that prevents unsafe or misrouted actions

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:10 PM EST.*
