# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

### Triage Decision Flow

The `classify_tier()` function follows a strict waterfall:

1. **Explicit `@mention` override** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Terms like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to the `ROUTER_URL` endpoint using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is 2.5 seconds.
6. **Hard fallback** — If the model call fails, a final keyword check defaults to STRATEGY or CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports its inference endpoint from `config.py` via `ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `dom_verify.py` | Domain and service verification |
| `replay_gate.py` | Replay/rollback gating logic |
| `state_lock.py` | Concurrency-safe state locking |

### Guardrails

- **No external HTTP calls** from triage—only `urllib` to the local inference endpoint.
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible classifications.
- **Timeout enforcement** — 2.5-second hard cap prevents blocking the dispatch pipeline.
- **Keyword-first design** — The local model is a last resort, not the primary path, reducing dependency on model availability.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple nodes using dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and registers a systemd service named `raphael-mapper` on port **8003**.

### deploy_raphael_tts_ubuntu.yml

Deploys the TTS (Text-to-Speech) server and pipeline on Ubuntu compute nodes (default: `thinkpad-p53`). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up Piper TTS with the `en_US-amy-medium` voice model, downloading ONNX weights from Hugging Face. Install directory: `/opt/raphael-tts`, with Piper at `/opt/piper`.

### deploy_ai_master.yml

Deploys the AI master service with a systemd unit file. This is the primary orchestration node that hosts the router triage endpoint and dispatches to downstream models.

### Systemd Integration

All Raphael services run as systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd path and enables them. Services run under dedicated system users with minimal privileges.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| raphael-mapper | `orin-nano` | 8003 |
| raphael-tts | `thinkpad-p53` | (dynamic) |
| ai-master | (orchestrator) | (varies) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of a fault |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **Kanban** | A workflow management method using visual boards to track work items through stages |
| **Ansible** | An open-source automation tool for configuration management and application deployment |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **venv** | Python virtual environment — an isolated Python installation for a project |
| **Piper** | A fast, local neural TTS system optimized for edge deployment |
| **TRIAGE_SYSTEM** | The system prompt sent to the fallback model instructing it to classify prompts into tiers |
| **ROUTER_URL** | The base URL of the local inference endpoint used for prompt classification |
| **Guardrails** | Constraints and safety checks that prevent misrouting or uncontrolled execution |
| **Waterfall** | A

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:31 PM EST.*
