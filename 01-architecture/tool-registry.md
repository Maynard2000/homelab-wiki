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
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is sent to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.
6. **Hard fallback** — If the [LLM](/glossary#llm) call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Config Key | Purpose |
|-----------|---------|
| `ROUTER_URL` | Base URL of the local inference endpoint (from `config.py`) |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the model to reply with exactly one word. The user prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool suite. Recent changes include:

| Module | Function |
|--------|----------|
| `architect_ops.py` | Architecture-level planning and multi-file surgery |
| `contract_ops.py` | Contract validation and enforcement |
| `dom_verify.py` | Domain verification for web contract mapping |
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `replay_gate.py` | Replay gating to prevent duplicate actions |
| `state_lock.py` | State locking for concurrent safety |

These modules are invoked by the AI agent after routing. The `dom_verify.py` and `contract_ops.py` modules tie directly into the **Raphael AST Repo & Web Contract Mapper** service deployed on `orin-nano`.

### Guardrails

- **Triage timeout** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic inference** — `temperature: 0.0` ensures reproducible routing decisions.
- **State locking** — `state_lock.py` prevents concurrent tool invocations from conflicting.
- **Replay gating** — `replay_gate.py` blocks duplicate or stale action replays.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` on `orin-nano`:

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Service user | `raphael` (system, nologin) |

The playbook creates a dedicated system user, sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and installs mapper dependencies. The service runs as a systemd unit under the `raphael` user.

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml`:

| Setting | Value |
|---------|-------|
| Host | `thinkpad-p53` (default worker) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies include `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `curl`. The voice model is fetched from Hugging Face as an ONNX file with its companion JSON config.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the AI master service, copying the unit file to the appropriate systemd path and enabling it.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Inference (router) | local endpoint | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **CHUNK** | A segment of text or data processed as a unit; in routing context, the truncated prompt sent to the classifier. |
| **LLM** | Large Language Model — the AI model used for inference and classification tasks. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RAG** | Retrieval-Augmented Generation — a technique combining document retrieval with LLM generation for grounded answers. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations used throughout the homel

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:17 AM EST.*
