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

### Routing Decision Flow

The classifier applies rules in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words that contain no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, a JSON payload is sent to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On timeout or exception, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` maps to a specific operational domain:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

These modules are invoked by the AI agent after routing. The registry acts as the guardrail: no tool executes unless the prompt has been classified and dispatched through the triage layer.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates the system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed on `thinkpad-p53` (default target, overridable via `target_worker`) via `deploy_raphael_tts_ubuntu.yml`:

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The voice model ONNX and JSON config files are fetched from Hugging Face (URLs stored as base64-encoded strings in the playbook vars).

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the core AI master service, copying the unit file to the appropriate systemd path.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | (configured in playbook) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **RCA** | Root-Cause Analysis — the process of identifying the fundamental reason for a fault or failure. |
| **LLM** | Large Language Model — the AI model class powering chat, code, and strategy responses. |
| **JSON** | JavaScript Object Notation — a lightweight text format used for structured data exchange between services. |
| **systemd** | The init system and service manager on Linux; controls how background services start, stop, and restart. |
| **Ansible playbook** | A YAML file defining automated tasks for configuring and deploying software across servers. |
| **Kanban** | A workflow management method using visual boards; here it refers to the task-runner framework that executes AI-dispatched tool operations. |
| **Guardrails** | Safety and governance rules that constrain what the AI can do, ensuring prompts are classified before any tool executes. |
| **Triage** | The initial classification step that

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:32 AM EST.*
