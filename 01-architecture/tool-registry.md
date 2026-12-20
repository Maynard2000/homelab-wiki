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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known target identifiers (hostnames, file extensions), it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. These modules handle the full operational surface: file I/O, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture decisions, contract management, and heartbeat monitoring.

### Deployment Targets

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

This playbook deploys the Raphael Mapper service on `orin-nano`:

- **Service user**: `raphael` (system user, no login shell, no home directory)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Steps**: Creates the system user, creates the install directory with `0755` permissions, sets up a Python virtual environment, and installs mapper dependencies.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

This playbook deploys the Raphael TTS (Text-to-Speech) server on a configurable Ubuntu compute node (defaults to `thinkpad-p53`):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: Defaults to `maynard` (the Ansible user)

### AI Master Deployment (`deploy_ai_master.yml`)

The AI Master playbook handles systemd unit creation and service registration for the core AI orchestration layer, deployed via `ansible.builtin.copy` to the appropriate systemd unit path.

### Guardrails Summary

The registry enforces guardrails at multiple levels:

- **Routing guardrails**: Tier classification prevents low-complexity prompts from consuming expensive model resources, and high-complexity prompts from being handled by undersized models.
- **Tool guardrails**: The Kanban tool modules provide state locking (`state_lock.py`) and replay gating (`replay_gate.py`) to prevent duplicate or conflicting operations.
- **Timeout guardrails**: The triage LLM call has a hard 2.5-second timeout, ensuring the routing layer never becomes a bottleneck.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5, 14B, 32B) |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **RCA** | Root Cause Analysis — diagnosing the fundamental reason behind a failure |
| **Kanban** | A visual task management methodology; here it refers to the task runner framework |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Systemd** | The init system and service manager on Linux; manages daemon lifecycle |
| **Ansible** | An automation tool for provisioning and configuration management |
| **Piper** | A neural TTS system used for local voice synthesis |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **Guardrails** | Constraints and safety checks that prevent misrouting, duplicate actions, or resource waste |
| **Tier** | A classification level (CHAT, CODE, STRATEGY) determining which model handles a request |
| **Mention

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:56 AM EST.*
