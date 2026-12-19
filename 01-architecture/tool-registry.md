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

### Decision Flow

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "restart" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from `config.py`, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Only the first 500 characters of the prompt are sent to the model to keep payload size minimal.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |
| `heartbeat_ops.py` | Heartbeat monitoring and reporting |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic classification** via `temperature: 0.0` on the fallback model.
- **Timeout enforcement** — 2.5-second hard cap on LLM triage calls prevents blocking.
- **Graceful degradation** — If the LLM fallback fails, the system falls back to keyword re-checks and defaults to CODE.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as a systemd service named `raphael-mapper` on port 8003.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (configurable via `target_worker`):
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with the `en_US-amy-medium` voice model.
- Installs to `/opt/raphael-tts` with a separate `/opt/piper` directory for the voice engine.

**`deploy_ai_master.yml`** handles systemd unit deployment for the AI master service, copying unit files to the appropriate systemd directory.

### Router Integration

The router triage module runs as part of the main AI orchestration layer. It is imported by the dispatcher, which calls `classify_tier(prompt)` on every incoming message before routing to the appropriate model endpoint. The `ROUTER_URL` must point to a running inference server exposing an OpenAI-compatible `/chat/completions` endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method for identifying the fundamental cause of a fault or problem. |
| **LLM** | Large Language Model — an AI model trained on large text corpora to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM responses with retrieved knowledge base content. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible** | An open-source automation tool for configuration management and application deployment. |
| **Piper** | A fast, local neural TTS system optimized for edge and embedded hardware. |
| **`@mention`** | An explicit routing override where a user prefixes a prompt with a tag like `@1

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:17 AM EST.*
