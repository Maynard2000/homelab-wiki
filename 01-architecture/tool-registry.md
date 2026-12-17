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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B/35B-class model |

### Routing Decision Flow

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words that contain no known hostnames or file extensions default to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is 2.5 seconds.
6. **Final fallback** — On LLM failure or timeout, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word—`CHAT`, `CODE`, or `STRATEGY`—and provides concise definitions for each tier.

Key configuration constants embedded in the classifier:

- **Known targets** — Hostnames and file extensions (`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) used to distinguish short technical prompts from casual chat.
- **Tool triggers** — A tuple of ~30 keywords covering hardware queries, service management, deployment, and status checks.
- **Strategy triggers** — A tuple of ~11 keywords for architecture-level work.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. These modules handle the full lifecycle: reading/writing files, managing git state, performing root-cause analysis, verifying domain configurations, gating replays, locking state to prevent conflicts, and maintaining heartbeat signals.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Repo & Web Contract Mapper | `orin-nano` | 8003 |
| Raphael TTS Server & Pipeline | `thinkpad-p53` (default) | — |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` as the install directory.
- Creates a Python virtual environment under the service user.
- Installs mapper dependencies and configures the service on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a configurable worker node (defaults to `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from HuggingFace.
- Runs under the `maynard` user by default (configurable via `ansible_user`).

**`deploy_ai_master.yml`** handles systemd unit deployment for the AI master service, copying the unit file to the appropriate systemd path.

### Guardrails Summary

- **No external API calls** — Triage uses only `urllib` against the local inference endpoint.
- **Deterministic fallback** — `temperature: 0.0` and `max_tokens: 6` ensure the LLM classifier produces a single-word, repeatable result.
- **Timeout protection** — 2.5-second timeout prevents triage from blocking the pipeline.
- **Graceful degradation** — If the LLM call fails, the system falls back to keyword matching with STRATEGY as the final default for ambiguous cases.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — the AI model class used for inference and classification. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, used here for the Piper TTS voice model. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Guardrails** | Safety constraints built

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:25 AM EST.*
