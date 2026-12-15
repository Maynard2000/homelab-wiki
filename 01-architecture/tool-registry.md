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

### Router Triage Logic (`router_triage.py`)

The classifier follows a strict priority waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE heuristic** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the LLM call fails, the strategy triggers are re-checked; anything remaining defaults to CODE.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` encapsulates a discrete capability:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/list files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning and design ops |
| `contract_ops.py` | Contract and interface validation |

These modules are invoked by the AI agent after routing, forming the execution layer beneath the triage decision.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, installs to `/opt/raphael-mapper`, sets up a Python venv, and configures a systemd unit (`raphael-mapper`) on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on the Ubuntu compute node (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit configuration.

All playbooks use `become: true` for privilege escalation and follow a consistent pattern: create system user → create install directory → set up Python venv → install dependencies → configure systemd service.

### Router URL Configuration

The triage module imports `ROUTER_URL` from `config.py`, which points to the local inference endpoint serving `qwen2.5-3b-instruct`. This endpoint exposes a standard `/chat/completions` API compatible with the OpenAI chat format.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **systemd** | The init system and service manager on Linux; controls how background services start, stop, and restart. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts between projects. |
| **idempotency** | The property that running an operation multiple times produces the same result as running it once—critical for replay gating. |
| **triage** | The process of quickly classifying and routing an incoming request to the right handler, borrowed from medical terminology. |
| **Kanban** | A workflow management method using visual boards; here it refers to the task runner that executes tool modules. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **`become: true`** | An Ansible directive meaning "run this task with elevated (root) privileges." |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:43 PM EST.*
