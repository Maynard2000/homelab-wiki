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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥ 601 chars | 32B+ model |

### Routing Decision Flow

The classifier evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the classifier re-checks strategy triggers; anything else defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/edit |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout cap** of 2.5 seconds on the fallback LLM call prevents blocking.
- **Prompt truncation** at 500 characters for the LLM path and 601-character threshold for automatic STRATEGY escalation.
- **Deterministic fallback** — if the LLM is unreachable, the classifier falls through to keyword matching, ensuring the system never stalls.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates the system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed on `thinkpad-p53` (default target, overridable via `target_worker`) via `deploy_raphael_tts_ubuntu.yml`:

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The voice model ONNX and JSON config files are fetched from Hugging Face (URLs stored as base64-encoded strings in the playbook vars).

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the AI master service, copying the unit file to the appropriate systemd path and enabling the service.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Inference endpoint | Local | Configured via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — the AI model that generates text responses; here, `qwen2.5-3b-instruct` is a 3-billion-parameter variant. |
| **Kanban** | A workflow management method using visual boards and cards; here, it refers to the task-runner framework that executes AI tool calls. |
| **Systemd** | The init system and service manager on Linux; it starts, stops, and monitors long-running services. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:50 PM EST.*
