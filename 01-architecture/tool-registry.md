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

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool surface. Recent changes touched `architect_ops.py` and `project_rag.py`, indicating active development on architecture-level operations and project-scoped retrieval-augmented generation. Each module is a self-contained Python file exposing functions that the kanban runner invokes as discrete tool calls.

### Key Configuration Points

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference server's OpenAI-compatible `/chat/completions` endpoint.
- **`TRIAGE_SYSTEM`** — The system prompt embedded in `router_triage.py` that constrains the fallback model to single-word tier classification.
- **Tool module imports** — The kanban runner discovers and loads tool modules from `app/tools/`, making them available as callable functions during agent execution.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael-related services are deployed across the homelab using dedicated Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs on `orin-nano` as a systemd service under a dedicated `raphael` system user (nologin shell, no home directory). It creates a Python virtual environment at `/opt/raphael-mapper/venv` and listens on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to a configurable worker node (default: `thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. The TTS pipeline uses the **Piper** voice engine with the `en_US-amy-medium` ONNX voice model, downloaded from Hugging Face. The Piper installation lives at `/opt/piper`.

### Systemd Integration

Services are managed as systemd units. The `deploy_ai_master.yml` playbook copies systemd unit files to the target host, ensuring services start on boot and can be monitored via `systemctl`. The Raphael user account follows a least-privilege pattern: system user, no login shell, no home directory, with file ownership scoped to the install directory.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | Configured via `ROUTER_URL` | HTTP (OpenAI-compat) |

### Playbook Execution

Playbooks are run from the `homelab-iac` repository. The TTS playbook accepts a `target_worker` variable for flexible host targeting. The mapper playbook targets `orin-nano` explicitly. Both use `become: true` for privilege escalation during installation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **RAG** — Retrieval-Augmented Generation. A technique where an AI model retrieves relevant documents or context before generating a response, improving accuracy over pure parametric knowledge.
- **TTS** — Text-to-Speech. Converting written text into spoken audio output.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used for static analysis and code mapping.
- **ONNX** — Open Neural Network Exchange. An open format for representing machine learning models, enabling cross-framework compatibility.
- **LLM** — Large Language Model. A neural network trained on large text corpora to generate and understand human language.
- **systemd** — The init system and service manager used by most modern Linux distributions; manages service lifecycle (start, stop, restart, enable on boot).
- **Ansible** — An automation tool for configuring and deploying software across multiple machines using YAML-based playbooks.
- **venv** — Python virtual environment. An isolated directory containing a Python installation and packages, preventing dependency conflicts between projects.
- **`@mention`** — A routing override syntax where a user prefixes a prompt with `@modelname` to force a specific tier or model.
- **Tier** — A classification level (CHAT, CODE, STRATEGY) that determines which model and toolchain handles a request.
- **Kan

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:13 AM EST.*
