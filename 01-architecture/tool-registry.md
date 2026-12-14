# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` follows a strict decision cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers and defaults to CODE.

The `ROUTER_URL` is imported from a `config` module, keeping the endpoint configurable without touching triage logic.

### Kanban Tool Modules

These modules live under `ee-kanban-runner/app/tools/` and represent the executable surface area available to routed agents:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay protection and idempotency gating |
| `state_lock.py` | Distributed state locking to prevent conflicts |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a dedicated system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies. The service runs as a systemd unit managed by the `raphael` user.

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable Ubuntu compute node (defaults to `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System user | `maynard` (default) |

System dependencies installed include `ffmpeg`, `yt-dlp`, `python3-venv`, `espeak-ng`, and `curl`. The TTS pipeline uses Piper with an ONNX voice model downloaded from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the primary AI orchestration node, ensuring the router triage endpoint and downstream tool dispatch are available as persistent services.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Router Triage (inference) | Local endpoint | Configured via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **RAG** — Retrieval-Augmented Generation. A technique where external knowledge is fetched and injected into a prompt to ground model responses in real data.
- **TTS** — Text-to-Speech. Converting written text into spoken audio, used here via the Piper voice engine.
- **ONNX** — Open Neural Network Exchange. An open format for representing machine learning models, enabling cross-platform inference.
- **AST** — Abstract Syntax Tree. A tree-structured representation of code used for static analysis and mapping.
- **RCA** — Root Cause Analysis. A systematic process for identifying the underlying cause of a fault or failure.
- **Kanban** — A workflow management method using visual boards to track work items through stages of completion.
- **Idempotency** — The property of an operation producing the same result whether executed once or multiple times, critical for replay-safe automation.
- **Systemd** — The init system and service manager on modern Linux distributions, responsible for starting and monitoring daemons.
- **Ansible Playbook** — A YAML file defining automated tasks and configurations to apply to target hosts.
- **`@mention`** — An explicit user directive in a prompt (e.g., `@32b`) that overrides automatic tier classification.
- **LLM** — Large Language Model. A neural network trained on text data capable of generation, classification, and reasoning tasks.
- **Guardrails** — Constraints and validation rules that prevent AI agents from taking unintended or unsafe actions.

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:39 PM EST.*
