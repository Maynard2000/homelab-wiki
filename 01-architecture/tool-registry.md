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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — Prompts ≤ 4 words with no known host or file-extension targets default to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On any exception, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

| Setting | Value | Notes |
|---------|-------|-------|
| Inference URL | `ROUTER_URL` (from `config.py`) | Local OpenAI-compatible endpoint |
| Fallback model | `qwen2.5-3b-instruct` | Lightweight, fast classification |
| Timeout | 2.5 seconds | Hard cap on LLM fallback call |
| Max tokens | 6 | Only needs one word back |
| Temperature | 0.0 | Deterministic output |

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with **only** one word: `CHAT`, `CODE`, or `STRATEGY`. This keeps the fallback path cheap and fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that the AI agent can invoke. Key modules:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files on target hosts |
| `git_ops.py` | Clone, pull, commit, push operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture-level planning |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Prompt truncation** — The fallback LLM call truncates input to 500 characters (`p[:500]`) to bound token usage.
- **Deterministic fallback** — If the LLM call fails or returns garbage, the system falls back to keyword re-evaluation, then defaults to CODE.

## Deployment & Wiring

### Deploy Playbooks

The homelab uses Ansible playbooks to deploy Raphael services across nodes:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` under `/opt/raphael-mapper`. The playbook:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Creates the install directory at `/opt/raphael-mapper` (mode `0755`).
- Sets up a Python virtual environment via `python3 -m venv`.
- Installs mapper dependencies and configures a systemd unit.
- Service listens on **port 8003**.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up Piper TTS with the `en_US-amy-medium` voice model, downloading ONNX weights from Hugging Face.

### AI Master (`deploy_ai_master.yml`)

Deploys the core AI master service with a systemd unit file. This is the primary orchestration node that hosts the inference endpoints the router triage depends on.

### Systemd Integration

All Raphael services run as systemd units under the dedicated `raphael` service user. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd directory and enables the service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, grounding its response in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — the AI model class powering text generation and classification. |
| **Ansible** | An

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:02 PM EST.*
