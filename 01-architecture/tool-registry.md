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

The classifier applies rules in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt heuristic** — Prompts of ≤4 words with no known host or file-extension targets default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies.
6. **Final fallback** — On timeout or error, strategy triggers are re-checked; otherwise CODE is the default.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The request payload caps output at 6 tokens with zero temperature for deterministic classification.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/ownership verification |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Prompt truncation** — User prompts are capped at 500 characters for the LLM fallback call, preventing token blowout.
- **Deterministic fallback** — If the LLM call fails, the system falls back to keyword re-evaluation, never to an unclassified state.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from corrupting shared state.
- **Replay gating** (`replay_gate.py`) ensures tool invocations cannot be replayed maliciously.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` as the install directory.
- Creates a Python virtual environment under the service user.
- Installs mapper dependencies and configures the service on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a compute node (defaults to `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from Hugging Face.

**`deploy_ai_master.yml`** handles systemd unit deployment for the AI master service, copying unit files to the appropriate systemd path.

### Systemd Integration

Services run under dedicated system users with minimal privileges. The `deploy_ai_master.yml` playbook manages systemd unit file placement, ensuring services start on boot and restart on failure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy with domain-specific knowledge. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a machine learning model trained on vast text data to understand and generate human-like language. |
| **Kanban** | A workflow management method using visual boards to track work items through stages (e.g., to-do, in-progress, done). |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the fundamental cause of a fault or problem. |
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using YAML-based playbooks. |
| **Systemd** | The init system and service manager used by most modern Linux distributions to start, stop, and manage background services. |
| **P

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:59 AM EST.*
