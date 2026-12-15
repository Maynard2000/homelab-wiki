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

## Configuration & Components

### Router Triage Logic (`router_triage.py`)

The classifier follows a strict priority waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Prompt length gate** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` route to STRATEGY.
4. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
6. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the model call fails or returns no match, the classifier re-checks strategy triggers and defaults to CODE.

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without code changes.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Commit, diff, branch ops |
| `trace_ops.py` | Trace capture & replay |
| `rca_ops.py` | Root-cause analysis |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract validation |

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | default |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper dependencies and configures the service on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from Hugging Face.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Systemd Integration

Services are managed as systemd units. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd path and enables them. The mapper service runs under the `raphael` system user with restricted privileges.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping |
| **CHAT** | Routing tier for simple conversational prompts; targets the smallest/fastest model |
| **CODE** | Routing tier for single-file scripts, tool lookups, and operational commands |
| **STRATEGY** | Routing tier for architecture, multi-file changes, and system-level planning |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models |
| **Piper** | A fast, local text-to-speech engine that uses ONNX voice models |
| **RCA** | Root-Cause Analysis — systematic diagnosis of the underlying cause of a problem |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **Triage** | The initial classification/routing step that determines which tier handles a prompt |
| **Kanban** | A visual workflow management system; here used as the framework for tool module organization |
| **Systemd** | The init system and service manager on Linux; controls how daemons start and run |
| **Ansible Playbook** | A YAML file defining automated deployment/configuration tasks |
| **Guardrails** | Constraints and rules that prevent the AI from taking unauthorized or unsafe actions |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:38 PM EST.*
