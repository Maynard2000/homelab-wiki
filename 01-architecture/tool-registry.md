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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the model call fails or returns nothing useful, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, list, and delete files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay protection and idempotency gating.
- **`state_lock.py`** — Distributed state locking to prevent concurrent mutations.
- **`architect_ops.py`** — High-level architecture planning operations.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Node health and heartbeat monitoring.

### Guardrails

The registry enforces guardrails at multiple levels:

- **Tier isolation** — Each tier targets a specific model class, preventing a simple greeting from consuming 32B compute.
- **Length-based escalation** — Prompts ≥601 characters automatically escalate to STRATEGY, ensuring complex requests get heavyweight models.
- **State locking** — `state_lock.py` prevents race conditions when multiple agents attempt concurrent file or git operations.
- **Replay gating** — `replay_gate.py` ensures idempotent execution, blocking duplicate or stale requests.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline on `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Services run under dedicated system users with `/usr/sbin/nologin` shells. The `deploy_mapper.yml` playbook creates the user, sets directory ownership to `0755`, and provisions the venv under the service user context. The AI master playbook copies a systemd unit file to the appropriate path for automatic startup and restart-on-failure behavior.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TTS** — Text-to-Speech. Converting written text into spoken audio output.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code.
- **RCA** — Root Cause Analysis. A method of problem diagnosis to identify the fundamental cause of a fault.
- **RAG** — Retrieval-Augmented Generation. A technique where an AI model retrieves relevant documents before generating a response.
- **DNS** — Domain Name System. The internet's phonebook, translating domain names to IP addresses.
- **Venv** — Python Virtual Environment. An isolated directory containing a Python installation and packages, preventing dependency conflicts.
- **Idempotent** — An operation that produces the same result whether run once or multiple times, preventing side effects from duplicates.
- **Systemd** — The init system and service manager on most Linux distributions, responsible for starting, stopping, and managing daemons.
- **Kanban** — A visual workflow management method using boards and cards to track work items through stages.

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:22 AM EST.*
