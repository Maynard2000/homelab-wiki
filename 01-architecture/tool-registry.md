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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible, multi-file surgery | 32B+ model |

## Configuration & Components

### Router Triage Logic (`router_triage.py`)

The classifier follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` route to STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no match, the classifier re-checks strategy triggers and defaults to CODE.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. Recent changes include updates to `dom_verify.py` (domain verification). The modules cover the full operational surface: file I/O, git management, root-cause analysis, trace inspection, replay gating, state locking, architecture planning, and contract enforcement.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across the homelab using Ansible playbooks stored in `homelab-iac/`:

| Playbook | Target Host | Port | Purpose |
|----------|-------------|------|---------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | AST Repo & Web Contract Mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — | TTS Server & Pipeline |
| `deploy_ai_master.yml` | (varies) | — | AI Master service + systemd unit |

### Key Deployment Patterns

- **Service user**: A dedicated system user (e.g., `raphael`) is created with `/usr/sbin/nologin` shell and no home directory.
- **Install directory**: Services install under `/opt/` (e.g., `/opt/raphael-mapper`, `/opt/raphael-tts`).
- **Python venv**: Each service gets an isolated virtual environment created via `python3 -m venv`.
- **System dependencies**: The TTS playbook installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `python3-pip`, and `curl` via apt.
- **Voice model**: The TTS pipeline uses `en_US-amy-medium` (Piper voices), downloaded from Hugging Face via base64-encoded URLs.
- **Systemd**: Services are registered as systemd units for automatic startup and restart-on-failure. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd directory.

### Port Assignments

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | (dynamic) |

### Guardrails Summary

- **No external API calls** from the triage layer—only local inference.
- **Timeout enforcement** at 2.5 seconds prevents blocking.
- **Deterministic fallback** ensures no prompt is ever left unrouted.
- **State locking** (`state_lock.py`) prevents concurrent conflicting operations.
- **Replay gating** (`replay_gate.py`) prevents duplicate or stale action execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structural representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — an AI model capable of understanding and generating text. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (e.g., Ansible). |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring services. |
| **Piper** | A fast, local neural TTS system optimized for edge deployment. |
| **TRIAGE_SYSTEM** | The system prompt sent to the fallback LLM instructing it to classify prompts into tiers. |
| **ROUTER_URL** | The base URL of the local inference endpoint used for the fallback classification call. |
| **Guardrails** | Safety constraints that prevent misrouting, duplicate execution, or uncontrolled actions. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:07 PM EST.*
