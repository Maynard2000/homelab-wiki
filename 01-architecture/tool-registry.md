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

The `classify_tier()` function in `router_triage.py` follows a strict cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On timeout or exception, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The user prompt is truncated to 500 characters before submission.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file. Recent changes span three modules:

- **`architect_ops.py`** — Architect-level operations for high-level system design tasks.
- **`dom_verify.py`** — Domain verification tooling for validating outputs against known schemas or contracts.
- **`project_rag.py`** — Project-scoped RAG (Retrieval-Augmented Generation) lookups, enabling agents to pull context from project-specific knowledge bases.

These tools are invoked by the AI agent after routing. The registry itself does not execute tools directly; it classifies and dispatches, then the agent runtime selects and calls the appropriate module.

## Deployment & Wiring

### Ports & Services

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` (default) | — |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as service `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a compute node (defaults to `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Uses the Piper TTS engine with voice model `en_US-amy-medium`.
- Installs to `/opt/raphael-tts` with a separate `/opt/piper` directory for the voice engine.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit creation.

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. Each Raphael service runs under a dedicated system user with no login shell, following homelab security conventions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a knowledge base before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used for API payloads. |
| **API** | Application Programming Interface — a defined way for software components to communicate. |
| **URL** | Uniform Resource Locator — the address of a network resource (e.g., the inference endpoint). |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, used by Piper TTS. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault or failure. |
| **RAG (project_rag.py)** | Project-scoped RAG module — enables agents to retrieve context from project-specific knowledge bases rather than a global corpus. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML playbooks. |
| **Kanban** | A visual workflow management method; here refers to the task-runner system that orchestrates AI agent work items. |
| **Tier**

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:10 PM EST.*
