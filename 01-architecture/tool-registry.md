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

The `classify_tier()` function executes a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *ansible*, *playbook*, *systemd* force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword scan** — Terms like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *restart* route to CODE.
6. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word—CHAT, CODE, or STRATEGY—making the classification deterministic and cheap.

### Deployment Targets

The registry's supporting services are deployed via Ansible playbooks across the homelab:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### TTS Pipeline

The TTS deployment (`deploy_raphael_tts_ubuntu.yml`) installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. It uses the Piper TTS engine with the `en_US-amy-medium` voice model, downloading ONNX weights and JSON config from HuggingFace. The service runs under the `raphael` user context with `piper` installed to `/opt/piper`.

### AST & Web Contract Mapper

Deployed on `orin-nano` via `deploy_mapper.yml`, this service runs as a systemd-managed process on port **8003** under a dedicated system user (`raphael`, shell `/usr/sbin/nologin`). It uses a Python virtual environment at `/opt/raphael-mapper/venv`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target Host | Key Action |
|----------|-------------|------------|
| `deploy_mapper.yml` | `orin-nano` | AST mapper on port 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | TTS + Piper voice |
| `deploy_ai_master.yml` | (variable) | AI Master systemd unit |

### Systemd & Service User

All Raphael services follow a consistent pattern:

- **Dedicated system user** — Created with `shell: /usr/sbin/nologin` and `create_home: false` for security isolation.
- **Install directory** — Owned by the service user at `/opt/<service-name>` with mode `0755`.
- **Python venv** — Isolated virtual environment created via `python3 -m venv`, with `creates` guard to ensure idempotency.
- **Systemd unit** — Deployed via `ansible.builtin.copy` to the systemd unit path, managed by the AI Master playbook.

### Port Assignments

- **8003** — Raphael AST Repo & Web Contract Mapper (`orin-nano`)
- **ROUTER_URL** — Local inference endpoint for triage LLM calls (configured in `config.py`)

### Guardrails Summary

The registry enforces guardrails at multiple levels: the triage classifier prevents misrouted prompts, the `@mention` system gives users explicit override control, the length heuristic catches overly complex requests, and the hard fallback ensures no prompt is ever dropped. The Kanban tool modules (`state_lock.py`, `replay_gate.py`) add execution-level guardrails preventing duplicate or conflicting operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping without executing the code. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local TTS engine that uses ONNX models for speech synthesis. |
| **LLM** | Large Language Model — a neural network trained on text that can generate and classify language. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into an LLM prompt to ground responses. |
| **Kanban** | A workflow management method using visual boards; here it refers to the task runner that executes tool modules. |
| **RCA** | Root Cause Analysis — systematic investigation to identify the fundamental reason for a fault or failure. |
| **Idempotency** | The property of an operation that can be applied multiple times without changing the result beyond the initial application. |
| **Systemd** | The init system and service manager on Linux; it starts, stops

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:54 PM EST.*
