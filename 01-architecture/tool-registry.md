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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B/35B-class model |

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `rag`, `wiki` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single configuration value:

- **`ROUTER_URL`** — Imported from `config.py`, this is the base URL of the local inference server (e.g., an Ollama or vLLM endpoint). The triage module appends `/chat/completions` to form the full request URL.

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Heartbeat and health monitoring |

### Guardrails

- **No external dependencies** in the triage path—only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The fallback LLM call has a hard 2.5-second timeout; failures silently fall through to the keyword-based default.
- **Deterministic fallback** — If the LLM is unreachable, the system never blocks; it resolves to STRATEGY or CODE based on keyword presence.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from conflicting.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution of deployment and mutation operations.

## Deployment & Wiring

### Ports & Hosts

| Hostname (`IP`) | Service | Port |
|------------------|---------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | varies |

### Ansible Playbooks

Three key playbooks handle deployment:

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` as the install directory, creates a Python virtual environment, and installs mapper dependencies. The service runs on port **8003** under systemd.

**`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS (Text-to-Speech) Server & Pipeline. Targets `thinkpad-p53` by default (configurable via `target_worker` variable). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `python3-pip`. Sets up `/opt/raphael-tts` and `/opt/piper` directories. Uses the `en_US-amy-medium` Piper voice model, downloaded from Hugging Face via base64-encoded URLs.

**`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file. Copies the systemd unit to the appropriate path and enables the service.

### Systemd Integration

All deployed services use systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies the unit file to the system path. The mapper service on `orin-nano` runs as the `raphael` system user with `become: true` for privilege escalation during installation.

### Wiring Summary

- The **router triage** runs as part of the main AI pipeline, calling the local inference endpoint at `ROUTER_URL`.
- The **kanban tool modules** are invoked by AI agents after routing, operating within the `ee-kanban-runner` application context.
- **Deployment playbooks** use Ansible with `become: true` for root-level operations, creating dedicated system users and virtual environments for isolation.
- The TTS pipeline on `thinkpad-p53` depends on `ffmpeg` for audio processing and `espeak-ng` for phonemization

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:01 AM EST.*
