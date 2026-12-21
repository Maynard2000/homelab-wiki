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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

## Configuration & Components

### Router Triage Decision Layers

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **Local model fallback** — For anything still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the model call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent tasks |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Health/heartbeat monitoring |

### Guardrails

- **No external HTTP calls** from the triage layer—only `urllib` to the local `ROUTER_URL`.
- **Prompt truncation** — The fallback model call caps input at 500 characters (`p[:500]`).
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible classifications.
- **Timeout enforcement** — 2.5-second timeout on the model call prevents blocking.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Runs as service `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config from HuggingFace).
- Runs under user `maynard` (or `ansible_user`).

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation.

### Systemd Integration

All deployed services use systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd path and enables them. The `raphael-mapper` service on `orin-nano` runs under the dedicated `raphael` system user for isolation.

### Router URL Configuration

The triage module imports `ROUTER_URL` from `config.py`, pointing to the local inference endpoint. This is the single external dependency—everything else runs in-process.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used throughout the stack. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web. |
| **RAM** | Random Access Memory — volatile memory used by running processes. |
| **GPU** | Graphics Processing Unit — a specialized processor used for AI inference and rendering. |
| **Triage** | Borrowed from medicine: quickly assessing and routing something to

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:39 PM EST.*
