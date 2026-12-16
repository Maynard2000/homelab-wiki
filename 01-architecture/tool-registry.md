# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B/35B-class model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **STRATEGY keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **CODE tool-trigger scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to the `ROUTER_URL` endpoint using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Default fallback** — If the model call fails or returns an unparseable response, STRATEGY triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The user prompt is truncated to 500 characters before submission.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay and idempotency gating |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract and interface validation |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Raphael AST Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install dir → provisions Python venv → installs mapper dependencies → deploys systemd unit.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (default, overridable via `target_worker` variable)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Model download:** ONNX voice model and JSON config fetched from HuggingFace via base64-encoded URLs.

### AI Master (`deploy_ai_master.yml`)

Deploys the AI Master service with a systemd unit file copied to the target host. This is the primary inference orchestrator that the router triage ultimately dispatches to.

### Guardrails

- **Triage timeout:** 2.5 seconds hard limit on the model fallback call.
- **Prompt truncation:** User prompts capped at 500 characters for the triage model call.
- **Deterministic output:** `temperature: 0.0` and `max_tokens: 6` ensure the triage model returns a single classification word with no hallucination.
- **Default-to-STRATEGY on failure:** If all classification layers fail, the system defaults to STRATEGY (the most cautious tier) when strategy keywords are present, otherwise CODE.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method for identifying the fundamental cause of a fault or failure. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **Piper** | A fast, local neural TTS engine designed for embedded and edge devices. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Idempotency** | The property of an operation producing the same result whether run once or multiple times. |
| **Systemd** | The init system and service manager used on most modern Linux distributions. |
| **Ansible** | An automation tool for configuring

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:27 PM EST.*
