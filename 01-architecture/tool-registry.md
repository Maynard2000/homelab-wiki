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

The `classify_tier()` function evaluates prompts in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — If all heuristics miss, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the strategy keyword list is re-checked; if no match, the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call post-routing:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace/log inspection |
| `dom_verify.py` | Domain/DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Health/heartbeat checks |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic fallback** — If the LLM returns an unparseable response, the system falls back to keyword matching and defaults to CODE.
- **Prompt truncation** — Input is capped at 500 chars for the LLM call; the full prompt is only used for length-based tier detection (≥ 601 chars → STRATEGY).

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up `/opt/raphael-tts` and `/opt/piper` with the `en_US-amy-medium` voice model.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

All deployed services run as systemd units under a dedicated `raphael` system user with `/usr/sbin/nologin` shell and no home directory. The mapper service (`raphael-mapper`) is configured to start on boot and listen on port 8003.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis that identifies the fundamental cause of a fault rather than just symptoms. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to understand and generate human-like language. |
| **DNS** | Domain Name System — the internet's directory service that translates domain names to IP addresses. |
| **Venv** | Python Virtual Environment — an isolated Python environment that keeps project dependencies separate from the system Python. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages. |
| **Triage**

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:45 PM EST.*
