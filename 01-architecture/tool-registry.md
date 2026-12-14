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

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "restart" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config.py` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating & idempotency |
| `state_lock.py` | Concurrent state locking for agents |

### Guardrails

- **Deterministic fallback** — Temperature is pinned to `0.0` on the triage model to eliminate classification drift.
- **Timeout ceiling** — The `urllib` call enforces a hard 2.5-second timeout; any exception falls through to the keyword-based final fallback.
- **Prompt truncation** — User prompts are truncated to 500 characters before being sent to the triage model, preventing token overflow.
- **State locking** — `state_lock.py` prevents concurrent tool invocations from corrupting shared state during multi-step operations.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael components are deployed across multiple homelab nodes using dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` with these key parameters:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Python venv**: Created at `/opt/raphael-mapper/venv` under the `raphael` service user

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable):

- **Install directories**: `/opt/raphael-tts` and `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### AI Master Deployment (`deploy_ai_master.yml`)

Handles systemd unit creation and service registration for the primary AI orchestration process.

### Port & Network Summary

| Service | Host | Port |
|---------|------|------|
| raphael-mapper | `orin-nano` | 8003 |
| Triage inference | (local endpoint) | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method for identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies external knowledge to an LLM at inference time. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language. |
| **Ansible** | An open-source automation tool for configuration management and application deployment using YAML playbooks. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **venv** | Python virtual environment — an isolated directory tree containing a Python installation for a project. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Idempotency** | The property of an operation that can be applied multiple times without changing the result beyond the initial application. |
| **`@mention`** | A routing override syntax where a user prefixes a prompt with `@modelname`

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:27 PM EST.*
