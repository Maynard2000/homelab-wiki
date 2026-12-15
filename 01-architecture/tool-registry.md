# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), and architect operations (`architect_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms such as `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `inventory`, `search`, `rag`, `wiki`, and `log` route to CODE.
5. **Local model fallback** — For anything still ambiguous, a JSON payload is sent to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the model call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool modules that AI agents call post-routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level operations |

### Key Configuration

The router URL is imported from `config.py` (`ROUTER_URL`), pointing to the local inference server. The triage system prompt is hardcoded in `TRIAGE_SYSTEM` and instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael's supporting services are deployed through dedicated Ansible playbooks in the `homelab-iac` repository:

| Playbook | Target Host | Port | Service Name |
|----------|------------|------|--------------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | raphael-mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — | raphael-tts |
| `deploy_ai_master.yml` | Various | — | ai-master |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Key details:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Port**: `8003`
- Creates a Python virtual environment under the install directory and installs mapper dependencies.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS (Text-to-Speech) Server & Pipeline on an Ubuntu compute node (defaults to `thinkpad-p53`):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit. This is the primary orchestration service that ties into the router triage pipeline.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| AI Master | varies | varies |
| Raphael TTS | `thinkpad-p53` | varies |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis to identify the fundamental cause of a fault. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are retrieved and injected into an LLM prompt to improve accuracy. |
| **LLM** | Large Language Model — a neural network trained on massive text corpora to generate and understand language. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used for API payloads. |
| **API** | Application Programming Interface — a set of definitions and protocols for building and integrating software. |
| **systemd** | The init system and service manager used by most modern Linux distributions to manage daemons. |
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. |
| **venv** | Python Virtual Environment — an isolated Python environment preventing dependency conflicts. |
| **idempotency** | The property of an operation that can be applied multiple times without changing the result beyond the initial application. |
| **triage**

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:16 PM EST.*
