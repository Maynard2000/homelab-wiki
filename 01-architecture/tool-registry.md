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
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the strategy keyword list is re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

- **`ROUTER_URL`** — Base URL of the local OpenAI-compatible inference endpoint (imported from `config.py`).

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module lives under `ee-kanban-runner/app/tools/` and is invoked by the AI agent after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture diagram ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout cap** of 2.5 seconds on the LLM fallback call prevents blocking.
- **Deterministic fallback** ensures the system never hangs on an unclassifiable prompt.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from corrupting shared resources.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Inference Endpoint | local node | per `ROUTER_URL` |

### Ansible Playbooks

Three key playbooks manage deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up a Python venv at `/opt/raphael-mapper`, and registers a systemd service (`raphael-mapper`) on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model (`en_US-amy-medium`) at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under a non-privileged system user (`raphael` with `/usr/sbin/nologin`). The playbooks use `ansible.builtin.copy` to install unit files and `become: true` for elevated privileges.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **RCA** | Root-Cause Analysis — systematic identification of the underlying cause of a fault or failure. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and classify language. |
| **JSON** | JavaScript Object Notation — a lightweight, text-based data interchange format. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The default init system and service manager on most Linux distributions; manages daemons, startup order, and logging. |
| **Kanban** | A visual workflow management method; here it refers to the task-runner framework that dispatches tool modules. |
| **`@mention`** | A routing override syntax (e.g., `@32b`) that forces a prompt to a specific tier regardless of content analysis. |
| **Guardrail** | A constraint or safety check that prevents a system from taking unintended or unsafe actions. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing—borrowed from medical emergency terminology. |
| **Ansible

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:02 AM EST.*
