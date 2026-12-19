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

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words that contain no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unrecognised response, strategy triggers are re-checked; otherwise the prompt defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Function |
|--------|----------|
| `file_ops.py` | Read, write, and manage files |
| `git_ops.py` | Git operations (clone, commit, push) |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain verification checks |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Heartbeat and health monitoring |

## Deployment & Wiring

### Service Deployment via Ansible

Raphael components are deployed using Ansible playbooks from the `homelab-iac` repository. Key playbooks include:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, installs to `/opt/raphael-mapper`, sets up a Python virtual environment, and binds the service to **port 8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on a compute node (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up Piper TTS with the `en_US-amy-medium` voice model, and configures the pipeline under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file for process management.

### Port Assignments

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| TTS Pipeline | `thinkpad-p53` | (default) |

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. Each service runs under a dedicated system user with `/usr/sbin/nologin` shell and no home directory, following least-privilege conventions.

### Guardrails Summary

- **No external API calls** — Triage uses only `urllib` against the local inference endpoint.
- **Timeout enforcement** — The LLM fallback has a hard 2.5-second timeout.
- **Deterministic fallback** — If the LLM is unreachable, keyword-based fallback ensures the prompt is never dropped.
- **State locking** — `state_lock.py` prevents concurrent conflicting operations.
- **Replay gating** — `replay_gate.py` ensures idempotent execution of tool invocations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structural representation of source code used for analysis and mapping. |
| **CHAT** | Routing tier for simple conversational prompts (greetings, acknowledgments) handled by a lightweight model. |
| **CODE** | Routing tier for single-file scripts, tool lookups, git operations, and status checks handled by a mid-size model. |
| **STRATEGY** | Routing tier for architecture decisions, multi-file surgery, Ansible playbooks, and root-cause diagnosis handled by a large model. |
| **LLM** | Large Language Model — the AI model used for inference and text generation. |
| **RCA** | Root-Cause Analysis — systematic identification of the underlying cause of a problem. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies external knowledge to an LLM at inference time. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine used for voice generation in the homelab. |
| **Idempotency** | The property that

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:00 PM EST.*
