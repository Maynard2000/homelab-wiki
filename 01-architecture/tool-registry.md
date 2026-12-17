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

The classifier follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — Prompts ≤4 words with no known host or file-extension target default to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the classifier re-checks strategy triggers; anything else defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL` and communicates via a standard OpenAI-compatible `/chat/completions` payload. Key parameters:

| Setting | Value | Purpose |
|---------|-------|---------|
| Model | `qwen2.5-3b-instruct` | Lightweight classifier |
| `max_tokens` | `6` | Single-word output only |
| `temperature` | `0.0` | Deterministic routing |
| Timeout | `2.5s` | Edge-hardware safe |
| Prompt truncation | 500 chars | Keeps payload small |

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Domain |
|--------|--------|
| `file_ops.py` | Read/write/edit files |
| `git_ops.py` | Commit, push, diff |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture ops |
| `contract_ops.py` | Contract ops |
| `heartbeat_ops.py` | Heartbeat/health |

### Known Host Targets

The classifier recognizes these hostnames as CODE-tier signals when they appear in prompts: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Runtime | Python venv under service user |

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions a Python virtual environment, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. The voice model and its ONNX config are fetched from HuggingFace via base64-encoded URLs.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the core AI master process, ensuring the router triage and downstream tool dispatch are available as a persistent service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models |
| **LLM** | Large Language Model — a neural network trained on text for generation tasks |
| **RCA** | Root-Cause Analysis — identifying the underlying cause of a fault |
| **RAG Knowledge Hits** | Documents retrieved from a vector store that match the current query context |
| **Kanban** | A workflow management method using visual boards to track work items |
| **Systemd** | The init system and service manager on modern Linux distributions |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Tier** | A routing classification level (CHAT, CODE, STRATEGY) determining which model handles a request |
| **Guardrails** | Constraints and rules that prevent unsafe or misrouted actions |
| **Playbook** | An Ansible automation script defining deployment steps |
| **`@mention`** | An explicit user tag (e.g., `@32b`) that overrides automatic routing |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:54 AM EST.*
