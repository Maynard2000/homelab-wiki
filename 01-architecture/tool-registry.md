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
| STRATEGY | `@32b`, `@strategist`, architecture, multi-file | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt ≥601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/edit files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Health check and heartbeat monitoring |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

This playbook deploys the Raphael mapper service on `orin-nano`:

- **Service user**: `raphael` (system account, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Steps**: Creates system user → creates install directory → sets up Python venv → installs mapper dependencies → deploys systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

This playbook deploys the text-to-speech pipeline on the Ubuntu compute node (defaults to `thinkpad-p53`):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: Uses `ansible_user` (defaults to `maynard`)

### AI Master Deployment (`deploy_ai_master.yml`)

The AI master playbook handles systemd unit creation and deployment for the core AI orchestration service, copying unit files to the appropriate systemd path on the target host.

### Guardrails Summary

- **Triage timeout**: 2.5 seconds max for fallback LLM classification.
- **Deterministic inference**: `temperature: 0.0` ensures reproducible routing.
- **Prompt truncation**: Input capped at 500 chars for the fallback model.
- **Default fallback**: If all else fails, CODE is the default tier—safe for tool execution without risking unintended STRATEGY-level system changes.
- **State locking**: `state_lock.py` prevents concurrent conflicting operations.
- **Replay gating**: `replay_gate.py` ensures idempotent execution of deployment and mutation tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on text to generate and understand language. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. |
| **Systemd** | The init system and service manager on modern Linux distributions. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:34 PM EST.*
