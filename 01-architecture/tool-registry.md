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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Hard fallback** — If the LLM call fails or returns an unrecognizable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key configuration parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| `max_tokens` | 6 | Limits fallback LLM output |
| `temperature` | 0.0 | Deterministic classification |
| `timeout` | 2.5s | Prevents triage stalling |
| Prompt truncation | 500 chars | Caps input to fallback model |

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module invoked by the AI agent after routing. These cover the full operational surface: file manipulation, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture planning, contract management, and heartbeat monitoring.

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Host | Role | Service | Port |
|------|------|---------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | raphael-mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | raphael-tts | — |
| Various | AI Master deployment | ai-master | — |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd-managed service:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory**: `/opt/raphael-mapper` (mode `0755`)
- **Virtual environment**: Python 3 venv at `/opt/raphael-mapper/venv`
- **Service port**: `8003`
- **Systemd unit**: Managed via `ansible.builtin.copy` to the systemd directory

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable):

- **Install directories**: `/opt/raphael-tts` and `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: Defaults to `maynard` (via `ansible_user`)

### AI Master (`deploy_ai_master.yml`)

Handles systemd unit deployment for the core AI master service, copying the unit file to the appropriate systemd path.

### Guardrails Summary

The registry enforces guardrails at multiple layers:

- **Routing guardrails**: Strict keyword lists and mention overrides prevent misrouted prompts.
- **Timeout guardrails**: 2.5-second cap on fallback LLM calls prevents cascading delays.
- **Determinism guardrails**: `temperature: 0.0` ensures reproducible classifications.
- **Fallback guardrails**: Hard-coded defaults prevent unclassified prompts from stalling.
- **State guardrails**: `state_lock.py` and `replay_gate.py` prevent conflicting operations and duplicate executions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **LLM** | Large Language Model — AI models capable of understanding and generating text |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — technique that supplements LLM responses with retrieved documents |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Kanban** | A workflow management method using visual boards to track work items through stages |
| **Systemd** | The init system and service manager used by most modern Linux distributions |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines |
| **Venv** | Python virtual environment — an isolated directory

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:16 PM EST.*
