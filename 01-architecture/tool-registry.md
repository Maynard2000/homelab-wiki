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
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to `{ROUTER_URL}/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the model call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |

### Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction string that constrains the fallback model to output exactly one tier word.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as a systemd service named `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on the Ubuntu compute node (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` ONNX voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under its own systemd unit. The mapper service (`raphael-mapper`) runs as the `raphael` system user with `/usr/sbin/nologin` shell, ensuring no interactive login is possible. The TTS pipeline runs under the deploying user (default: `maynard`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **Kanban** | A visual workflow management method; here it refers to the task-tracking system that drives AI agent work items. |
| **Systemd** | The init system and service manager on Linux; it starts, stops, and monitors daemons. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **`@mention`** | A user-typed tag (e.g., `@router`, `@tactician`) that overrides automatic routing and forces a specific tier or model. |
| **Guardrails** | Constraints and rules that prevent the AI from taking unintended actions, such as tier classification limits and state locks. |
| **Triage** | The initial classification step that determines which tier or model handles a request, analogous to medical triage. |
| **Playbook** | An Ansible automation script defining a sequence of tasks to configure or deploy software on target hosts. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:07 PM EST.*
