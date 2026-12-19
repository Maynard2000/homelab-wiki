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
| CHAT | Greetings, `@router`, `@3b`, short msgs ≤4 words | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git/file ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool-trigger scan** — Keywords like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model replies with a single tier word.
7. **Final fallback** — If the model call fails or returns an unrecognised word, the triage re-checks strategy triggers; otherwise it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and manage files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay protection and idempotency gating.
- **`state_lock.py`** — Distributed state locking to prevent conflicting operations.
- **`architect_ops.py`** — High-level architecture planning and multi-file surgery.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Service health heartbeat monitoring.

### Known Host Targets

The triage recognises these hostnames as routing signals: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` (nologin shell, no home).
- Sets up `/opt/raphael-mapper` with a Python venv.
- Installs mapper dependencies and configures the service on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a configurable worker (default: `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON) from Hugging Face.
- Runs as user `maynard` (or `ansible_user` override).

**`deploy_ai_master.yml`** handles systemd unit deployment for the AI master service, copying unit files to the appropriate systemd path.

### Guardrails Summary

- **No external API calls** in triage — all inference is local.
- **Timeout ceiling** of 2.5 seconds on the fallback model call.
- **Deterministic classification** via temperature 0.0.
- **Graceful degradation** — if the model is unreachable, triage falls back to keyword matching and defaults to CODE.
- **State locking** (`state_lock.py`) prevents concurrent conflicting tool executions.
- **Replay gating** (`replay_gate.py`) ensures idempotent operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook that translates domain names to IP addresses. |
| **GPU** | Graphics Processing Unit — a specialised processor used for AI inference and parallel computation. |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data exchange. |
| **Kanban** | A visual workflow management method; here it refers to the task-runner framework that executes AI-dispatched operations. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and reason about language. |
| **NLP** | Natural Language Processing — the field of AI focused on understanding and generating human language.

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:04 AM EST.*
