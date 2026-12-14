# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` implements a five-stage waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `rag`, `wiki`, `log`, and `inventory` route to CODE.
5. **Local model fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. If the call fails or times out (2.5 s), the function falls back to a final keyword check, defaulting to CODE.

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without touching triage logic.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manipulate files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch management |
| `rca_ops.py` | Root-cause analysis and diagnostic data collection |
| `state_lock.py` | Prevent concurrent tool execution conflicts |

These modules are invoked by the AI agent after routing. Each operates as a discrete, importable Python module—no network calls between them. State locking via `state_lock.py` ensures that parallel kanban tasks don't collide on shared resources.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a dedicated system user, sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and installs mapper dependencies. The service runs under systemd.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable target worker (defaults to `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System user | `maynard` (default) |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The TTS pipeline uses Piper for neural speech synthesis with the Amy medium-quality voice model, downloaded from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles deployment of the central AI orchestration service, including systemd unit file creation and configuration. This is the primary service that consumes the router triage output and dispatches work to the appropriate model endpoint.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Router Triage (inference) | Local endpoint | Configured via `ROUTER_URL` |

All services run under dedicated system users with minimal privileges. Ansible playbooks handle idempotent deployment—virtual environments are created only if absent (`creates` guard), and system users are ensured before directory setup.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, improving accuracy with domain-specific knowledge. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used by the mapper to analyze code relationships. |
| **TTS** | Text-to-Speech — converting written text into spoken audio; here powered by the Piper neural synthesis engine. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices, used here with the `en_US-amy-medium` voice model. |
| **Kanban** | A workflow management method using visual boards; in this context, the task execution framework that invokes tool modules. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of faults or failures in the homelab. |
| **Systemd** | The init system and service manager on Linux; all Raphael services run as systemd units for automatic startup and restart. |
| **Ansible** | An automation tool for configuration management and application deployment, used here via YAML playbooks. |
| **Idempotent** | A property of operations that can be applied multiple times without changing the result beyond the initial application—critical for reliable deployments. |
| **`@mention`** | An explicit routing override in the prompt (e.g., `@32b`) that bypasses keyword analysis and forces a specific tier. |
| **Tier** | A routing classification (CHAT, CODE, or STRATEGY) that determines which AI model and toolchain handles a request. |
| **`ROUTER_URL`** | The configured endpoint for the local inference server used by the

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:22 AM EST.*
