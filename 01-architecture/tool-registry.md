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

### Decision Cascade (router_triage.py)

The classifier runs a strict priority waterfall:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `status`, `deploy`, `git`, `restart`, `service`, `gpu`, `search`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — Remaining prompts are sent to `qwen2.5-3b-instruct` via the local `/chat/completions` endpoint with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for the first matching tier keyword.
6. **Hard fallback** — If the LLM call fails or returns nothing parseable, the classifier re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files on target hosts |
| `git_ops.py` | Clone, pull, commit, push operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper (`raphael-mapper`) | `orin-nano` | 8003 |
| Raphael TTS (`raphael-tts`) | `thinkpad-p53` | — |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed to `orin-nano` via `deploy_mapper.yml`:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Runtime:** Python virtual environment at `/opt/raphael-mapper/venv`
- **Systemd unit:** Managed via `ansible.builtin.copy` to the systemd directory

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions a Python venv, and installs dependencies.

### Raphael TTS Server & Pipeline

Deployed to `thinkpad-p53` (configurable via `target_worker` variable) via `deploy_raphael_tts_ubuntu.yml`:

- **User:** `maynard` (or `ansible_user` override)
- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **TTS engine:** Piper, with ONNX voice model and JSON config fetched via base64-encoded URLs

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the core AI master service, copying unit files to the appropriate systemd path.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents before generating a response |
| **DNS** | Domain Name System — the internet's phonebook mapping domain names to IP addresses |
| **Venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts |
| **Systemd** | Linux init system responsible for starting, stopping, and managing services |
| **Ansible** | Automation tool for configuring and deploying software across multiple hosts |
| **Kanban** | Visual workflow management system used here to track and dispatch AI agent tasks |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Guardrails** | Safety constraints that prevent AI agents from taking unauthorized or destructive actions |
| **Heartbeat** | Periodic signal sent by a service to confirm it is alive and responsive |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:58 PM EST.*
