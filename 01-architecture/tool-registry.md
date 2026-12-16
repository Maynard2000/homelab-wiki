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

The classifier follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt sent to the fallback model instructs it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Key parameters:

- **Model**: `qwen2.5-3b-instruct` (local, lightweight)
- **Max tokens**: 6 (classification only)
- **Temperature**: 0.0 (deterministic)
- **Timeout**: 2.5 seconds
- **Prompt truncation**: First 500 characters sent to the LLM

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. The registry governs which tools are available per tier and enforces guardrails such as state locking (`state_lock.py`) to prevent concurrent mutations and replay gating (`replay_gate.py`) to ensure idempotent execution.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible playbooks:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under the `raphael` system user, installed to `/opt/raphael-mapper` with its own Python venv. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `/opt/raphael-tts` using the Piper voice engine with the `en_US-amy-medium` model, requiring system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target Host | Key Details |
|----------|-------------|-------------|
| `deploy_mapper.yml` | `orin-nano` | Creates `raphael` system user, venv at `/opt/raphael-mapper`, port 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Installs ffmpeg, espeak-ng, Piper TTS, voice model `en_US-amy-medium` |
| `deploy_ai_master.yml` | (various) | Deploys AI master with systemd unit |

### Systemd & Ports

- **Raphael AST Mapper**: Runs on port **8003** on `orin-nano`, managed as a systemd service under user `raphael` (nologin shell, no home directory).
- **Raphael TTS**: Deployed on `thinkpad-p53` (or configurable via `target_worker` variable), uses the `maynard` user by default.
- **Router Triage**: Communicates with the local inference endpoint via `ROUTER_URL` (configured in `config.py`); no dedicated port—relies on the existing inference server.

### Guardrails Summary

- **No external dependencies** in the triage path—pure `urllib` + JSON.
- **State locking** prevents concurrent tool execution conflicts.
- **Replay gating** ensures operations are idempotent and safe to retry.
- **Contract operations** (`contract_ops.py`) validate that tool outputs conform to expected schemas before returning results.
- **Heartbeat operations** (`heartbeat_ops.py`) monitor agent liveness and report status.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating an AI response. |
| **LLM** | Large Language Model — the AI model class powering text generation and classification. |
| **Venv** | Python Virtual Environment — an isolated directory with its own Python packages. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing. |
| **Systemd** | The init system and service manager on Linux; manages daemons and startup. |
| **Kanban** | A workflow visualisation method; here refers to the task-runner framework. |
| **Guardrails** | Constraints and

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:22 AM EST.*
