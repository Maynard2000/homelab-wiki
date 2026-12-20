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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length override** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message heuristic** — If ≤ 4 words and no known hostnames or file extensions present, route to CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no match, default to STRATEGY if strategy triggers are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads `ROUTER_URL` from `config.py`, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing operations the AI agents can invoke:

| Module | Function |
|--------|----------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace capture & replay |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in the router—only `urllib.request` and `json` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic fallback** — If the LLM is unreachable, the system falls back to keyword matching rather than failing open.
- **State locking** (`state_lock.py`) prevents concurrent conflicting operations.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution of tool calls.

## Deployment & Wiring

### Ports & Hosts

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | Raphael AST Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python venv.
- Runs as a systemd service named `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`):
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with voice model `en_US-amy-medium` (ONNX format).
- Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.

**`deploy_ai_master.yml`** deploys the core AI master service with a systemd unit file.

### Systemd Integration

All Raphael services run as dedicated systemd units under the `raphael` system user. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd path and enables the service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — an AI model trained on text that can generate, classify, and reason about language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RCA** | Root-Cause Analysis — the process of identifying the fundamental reason for a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times—safe to retry. |
| **Systemd** | The init system and service manager on Linux; controls how background services start, stop, and restart. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Kanban** | A visual workflow management method; here it refers to the task-tracking system that drives AI agent work items. |
| **Triage** | Originally a

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:05 AM EST.*
