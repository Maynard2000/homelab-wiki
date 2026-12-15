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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible | 32B+ model |

### Routing Decision Flow

The classifier follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
6. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the LLM call fails or returns an unparseable response, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating and safety checks |
| `state_lock.py` | State locking for concurrent tasks |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |

### Guardrails

- **No external dependencies** in triage — only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic fallback** — On failure, the system never blocks; it resolves to STRATEGY or CODE based on keyword re-check.
- **Prompt truncation** — Input is capped at 500 characters for the LLM call to prevent token blowout.

## Deployment & Wiring

### Service Deployment

The Raphael ecosystem deploys across multiple nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Key Deployment Details

- **Raphael AST Mapper (`deploy_mapper.yml`)**: Runs on `orin-nano` as a systemd service under a dedicated `raphael` system user (nologin shell). Creates a Python venv at `/opt/raphael-mapper/venv`. Listens on port **8003**.
- **Raphael TTS (`deploy_raphael_tts_ubuntu.yml`)**: Deploys to `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`. Uses the Piper TTS engine with the `en_US-amy-medium` voice model. Voice ONNX and JSON config files are fetched from HuggingFace.
- **AI Master (`deploy_ai_master.yml`)**: Deploys the core AI orchestration service with a systemd unit file.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Inference endpoint | (via `ROUTER_URL`) | HTTP |

### Systemd & Playbook Patterns

All services follow a consistent Ansible pattern:
1. Create a dedicated system user with `/usr/sbin/nologin`.
2. Create the install directory with `0755` permissions.
3. Set up a Python virtual environment.
4. Install dependencies and copy service files.
5. Deploy a systemd unit and enable the service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **LLM** | Large Language Model — AI models trained on massive text corpora for generation tasks. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **system

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:27 PM EST.*
