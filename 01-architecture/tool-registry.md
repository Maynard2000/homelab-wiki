# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), and architect operations (`architect_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Routing Decision Flow

The classifier follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥601 → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `log`, `search`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The JSON payload sent to the model includes:

- **Model**: `qwen2.5-3b-instruct`
- **System prompt**: Instructs the model to reply with exactly one word—CHAT, CODE, or STRATEGY
- **User prompt**: Truncated to 500 characters
- **Parameters**: `max_tokens: 6`, `temperature: 0.0` (deterministic)

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` serves a specific operational domain:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, status |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level planning ops |

### Known Host Targets

The classifier recognizes these hostnames for routing context: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates the system user, install directory, Python venv, and installs mapper dependencies.

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the primary AI orchestration node.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| TTS Server | `thinkpad-p53` | (configured in playbook) |
| Router Inference | local endpoint | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root-Cause Analysis — systematic process of identifying the fundamental reason for a fault |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents before generating a response |
| **Kanban** | A workflow management method using visual boards to track work items through stages |
| **Idempotency** | Property where repeating an operation produces the same result without side effects |
| **Systemd** | Linux init system and service manager responsible for starting/stopping daemons |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Orin Nano** | NVIDIA edge AI computer module used in the homelab for lightweight inference |
| **Piper** | A fast, local neural TTS system used for voice generation |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks |
| **Tier** | A classification level (CHAT/CODE/STRATEGY) determining which model handles a request |
| **Guardrails** | Constraints and rules that prevent misrouting or unsafe tool

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:54 PM EST.*
