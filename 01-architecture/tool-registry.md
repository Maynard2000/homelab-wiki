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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤ 4 words with no known host/file targets default to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model returns exactly one tier word.
6. **Final fallback** — If the LLM call fails, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from `config.py`, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with only one word: CHAT, CODE, or STRATEGY. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module invoked by the AI agent after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract and schema validation |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |
| AI Master | (per playbook) | — |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed to `orin-nano` via `deploy_mapper.yml`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Setup**: Creates a Python virtual environment under the install directory, installs mapper dependencies, and configures a systemd unit for persistent operation.

### Raphael TTS Server & Pipeline

Deployed to `thinkpad-p53` (or a configurable `target_worker`) via `deploy_raphael_tts_ubuntu.yml`:

- **Install directories**: `/opt/raphael-tts` and `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: Runs under `ansible_user` (default: `maynard`)

### AI Master

Deployed via `deploy_ai_master.yml`, which provisions the systemd unit and supporting infrastructure for the primary AI orchestration service.

### Guardrails Summary

- **No external API calls** in triage — all inference is local.
- **Timeout enforcement** — 2.5-second hard cap on LLM fallback classification.
- **Deterministic overrides** — `@mention` tags and keyword triggers bypass the LLM entirely.
- **Default-safe fallback** — If all classification fails, CODE is the default tier (the most reversible action).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **API** | Application Programming Interface — a set of definitions for building software |
| **RAG** | Retrieval-Augmented Generation — combining search with generation for better answers |
| **Triage** | Rapid classification/prioritization of incoming requests |
| **Idempotency** | An operation that produces the same result whether run once or multiple times |
| **Systemd** | Linux init system and service manager controlling how daemons start/stop |
| **Ansible** | Automation tool for configuring and deploying software across servers |
| **Kanban** | A visual workflow system for tracking work items through stages |
| **`@mention`** | A tag in a prompt (e.g., `@router`) that explicitly selects a routing tier |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:16 PM EST.*
