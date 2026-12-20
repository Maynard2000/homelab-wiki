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
| CHAT | Greetings, `@router`, `@3b`, short msgs ≤4 words | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git/file ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
7. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `trace_ops.py` | Trace and log retrieval operations |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay gating to prevent duplicate actions |
| `state_lock.py` | State locking for concurrent task safety |
| `architect_ops.py` | Architecture-level planning operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Health-check and heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic inference** — `temperature: 0.0` and `max_tokens: 6` ensure the triage model never hallucinates beyond a single tier word.
- **Graceful degradation** — If the LLM fallback times out or errors, the function falls through to keyword-based defaults rather than blocking.
- **State locking** (`state_lock.py`) prevents race conditions when multiple agents operate on the same resources.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution of tool calls.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as a systemd service named `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the Raphael TTS Server & Pipeline:

- Targets `thinkpad-p53` (configurable via `target_worker` variable).
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `espeak-ng`, `curl`.
- Sets up Piper TTS with the `en_US-amy-medium` voice model.
- Installs to `/opt/raphael-tts` with a separate `/opt/piper` directory.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Systemd Integration

All Raphael services run as dedicated systemd units under the `raphael` system user. The Ansible playbooks use `become: true` for privilege escalation and `become_user` for running tasks as the service account. Each service is isolated with its own virtual environment and install directory under `/opt/`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **RAG** | Retrieval-Augmented Generation — technique that supplements LLM responses with retrieved documents |
| **DNS** | Domain Name System — the internet's phonebook mapping domain names to IP addresses |
| **API** | Application Programming Interface — a defined way for software components to communicate |
| **JSON** | JavaScript Object Notation — lightweight data

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:45 AM EST.*
