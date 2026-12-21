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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module. The registry dispatches to these based on the routed tier and the specific tool requested by the agent. Key modules include:

- **`file_ops.py`** — Read, write, and manage files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and manage git repositories.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Trace and log inspection.
- **`dom_verify.py`** — Domain and DNS verification.
- **`replay_gate.py`** — Replay gating to prevent duplicate or stale actions.
- **`state_lock.py`** — State locking to prevent concurrent conflicting operations.
- **`architect_ops.py`** — Architecture-level planning and multi-file surgery.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Service health and heartbeat monitoring.

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Raphael AST Mapper (`deploy_mapper.yml`)

The `deploy_mapper.yml` playbook targets `orin-nano` and performs the following:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell and no home directory.
- Creates the install directory `/opt/raphael-mapper` owned by the `raphael` user.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs mapper Python dependencies into the venv.
- Registers a systemd service named `raphael-mapper` listening on port **8003**.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

The TTS playbook targets `thinkpad-p53` (configurable via `target_worker` variable) and:

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up the Raphael TTS pipeline at `/opt/raphael-tts` with Piper TTS at `/opt/piper`.
- Downloads the `en_US-amy-medium` voice model (ONNX + JSON config) from Hugging Face.
- Runs under the `maynard` user (configurable via `ansible_user`).

### AI Master (`deploy_ai_master.yml`)

The AI Master deployment creates a systemd unit file for the core AI orchestration service, ensuring it starts on boot and restarts on failure.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | (via `ROUTER_URL`) | HTTP/JSON |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TTS** — Text-to-Speech. Converting written text into spoken audio output.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used for static analysis and mapping.
- **RCA** — Root Cause Analysis. A method of problem diagnosis that identifies the fundamental cause of a fault rather than just treating symptoms.
- **RAG** — Retrieval-Augmented Generation. A technique where an AI model retrieves relevant documents or data before generating a response, improving accuracy.
- **LLM** — Large Language Model. A machine learning model trained on large text corpora to generate and understand human language.
- **ONNX** — Open Neural Network Exchange. An open format for representing machine learning models, enabling cross-platform inference.
- **DNS** — Domain Name System. The internet

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:16 PM EST.*
