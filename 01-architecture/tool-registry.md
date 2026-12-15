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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log", "restart" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model returns a single tier word.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` serves a specific operational domain:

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

The **Raphael AST Mapper** (`deploy_mapper.yml`) deploys to `orin-nano` under `/opt/raphael-mapper`, running as a dedicated system user `raphael` with `/usr/sbin/nologin` shell. It creates a Python virtual environment and installs dependencies.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker` variable). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. The voice model used is `en_US-amy-medium` from Piper voices, downloaded via base64-encoded Hugging Face URLs. The TTS pipeline lives at `/opt/raphael-tts` with Piper at `/opt/piper`.

## Deployment & Wiring

### Ports & Services

| Service | Hostname | Port |
|---------|----------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS | `thinkpad-p53` | — |
| Inference (router) | local | per config |

### Systemd & Playbooks

The **AI Master** deployment (`deploy_ai_master.yml`) installs a systemd unit file via `ansible.builtin.copy`, ensuring the service starts on boot and restarts on failure. The mapper service runs under the `raphael` system user with `become: true` for privilege escalation.

The TTS playbook uses `ansible_user` (defaulting to `maynard`) and supports variable-driven host targeting via `target_worker`, making it portable across Ubuntu compute nodes.

### Guardrails Summary

- **No external API calls** — triage uses only `urllib` to a local endpoint.
- **Timeout enforcement** — 2.5-second hard timeout on LLM fallback.
- **Deterministic overrides** — `@mention` tags bypass all heuristics.
- **Graceful degradation** — failed LLM calls fall through to keyword-based defaults.
- **State locking** — `state_lock.py` prevents concurrent conflicting operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for analysis and mapping. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into prompts. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine that runs on edge hardware. |
| **LLM** | Large Language Model — the AI model class powering classification and generation. |
| **Kanban** | A workflow management system; here it refers to the task runner orchestrating tool invocations. |
| **RCA** | Root-Cause Analysis — systematic diagnosis of why a problem occurred. |
| **Idempotency** | The property that repeating an operation produces the same

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:48 AM EST.*
