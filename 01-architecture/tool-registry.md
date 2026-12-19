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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for the first matching tier keyword.
7. **Hard fallback** — If the LLM call fails or returns nothing usable, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction block that constrains the fallback model to output exactly one word. Key parameters:

- **Model**: `qwen2.5-3b-instruct` (local, low-latency)
- **Max tokens**: 6 (just enough for one tier word)
- **Temperature**: 0.0 (deterministic classification)
- **Timeout**: 2.5 seconds
- **Input truncation**: Prompts are capped at 500 characters for the fallback call

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. The registry governs which tools are available per tier—CODE-tier agents get file/git/trace tools, while STRATEGY-tier agents additionally access architect, contract, and RCA modules.

### Deployment Targets

The Raphael ecosystem deploys across multiple nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Ansible Playbooks

Three primary playbooks handle deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and binds the service to port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`), installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the Piper voice model (`en_US-amy-medium`), and configures `/opt/raphael-tts` and `/opt/piper`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Services run under dedicated system users with `systemd` unit files managed by Ansible. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd path and enables the service.

### Port Assignments

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | (via `ROUTER_URL`) | HTTP/JSON |

### Guardrails Summary

- **No external API calls** — All inference routes to local endpoints.
- **Deterministic fallback** — Temperature 0.0 ensures reproducible classifications.
- **Timeout enforcement** — 2.5-second hard cap prevents triage from blocking the pipeline.
- **Tier isolation** — Tool access is gated by tier; CODE agents cannot invoke STRATEGY-only modules.
- **State locking** — `state_lock.py` prevents concurrent conflicting operations across agents.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with fetched context |
| **LLM** | Large Language Model — the AI models that generate responses |
| **API** | Application Programming Interface — how software components communicate |
| **HTTP** | HyperText Transfer Protocol — the protocol used for web/service requests |
| **JSON** | JavaScript Object Notation — lightweight data format for structured messages |
| **venv** | Python Virtual Environment — an isolated Python package installation |
| **systemd** | Linux init system that manages services, their startup, and lifecycle |
| **Ansible** | Automation tool for configuring and deploying software across servers |
| **Kanban** | A visual workflow system; here refers to the task-runner framework |
| **Piper** | A neural TTS system used for

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:57 AM EST.*
