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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0`.
7. **Final fallback** — If the LLM call fails or returns an unrecognised word, the classifier defaults to STRATEGY if strategy keywords are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files on target hosts |
| `git_ops.py` | Clone, pull, commit, push operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning tasks |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Guardrails

- **No external API calls** — The router uses only `urllib` against the local inference endpoint. No cloud dependencies.
- **Deterministic fallback** — Temperature is set to `0.0` on the triage model call, ensuring reproducible classifications.
- **Timeout enforcement** — The 2.5-second timeout prevents triage from becoming a bottleneck.
- **Graceful degradation** — If the LLM fallback fails, the system falls back to keyword-based classification rather than erroring out.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up the install directory at `/opt/raphael-mapper` owned by `raphael`.
- Creates a Python virtual environment and installs mapper dependencies.
- Registers a systemd unit (`raphael-mapper`) running on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the Raphael TTS Server & Pipeline to the Ubuntu compute node (defaults to `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up directories at `/opt/raphael-tts` and `/opt/piper`.
- Downloads the Piper voice model `en_US-amy-medium` (ONNX + JSON config) from Hugging Face.
- Runs under user `maynard` (or `ansible_user` override).

**`deploy_ai_master.yml`** handles systemd unit deployment for the AI master service, copying the unit file to the appropriate systemd path.

### Systemd Integration

All deployed services register as systemd units, ensuring automatic restart on failure and boot-time startup. The mapper service runs as the dedicated `raphael` system user for security isolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the structure of code, used for analysis and mapping. |
| **RCA** | Root Cause Analysis — a method of problem decomposition to identify the fundamental cause of a fault. |
| **DNS** | Domain Name System — the internet's directory service translating domain names to IP addresses. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a machine learning model trained on text data to generate and understand language. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used for API requests and responses. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages background services

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:35 AM EST.*
