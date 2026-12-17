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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — A JSON payload is sent to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before sending to the LLM to bound token usage.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and manipulate files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and manage repositories.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay gating to prevent duplicate or stale actions.
- **`state_lock.py`** — State locking to prevent concurrent mutations.
- **`architect_ops.py`** — Architecture-level planning and diagramming.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Health-check and heartbeat monitoring.

### Known Host Targets

The triage classifier recognizes these hostnames as signals for CODE-tier routing: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via the `deploy_mapper.yml` Ansible playbook to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates the system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via `apt`: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. The voice model ONNX and JSON config files are fetched from Hugging Face via base64-encoded URLs.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the AI master node, ensuring the router and dispatch services start on boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis. |
| **LLM** | Large Language Model — the AI model class used for inference and text generation. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating a response. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **TRIAGE** | The classification step that assigns an incoming prompt to CHAT, CODE, or STRATEGY. |
| **Kanban** | A workflow management system; here it refers to the task-runner framework that executes tool modules. |
| **Systemd** | The init system and service manager on Linux; used to manage long-running daemons. |
| **Ansible Playbook** | A YAML file defining automated deployment and configuration tasks. |
| **Guardrails** | Constraints and rules that prevent the AI from taking unauthorized or unsafe

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:31 PM EST.*
