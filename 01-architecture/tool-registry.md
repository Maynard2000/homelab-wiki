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

### Triage Decision Flow

The classifier in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for the first matching tier word.
6. **Hard fallback** — If the LLM call fails or returns an unparseable result, the classifier re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

- **`ROUTER_URL`** — The base URL of the local OpenAI-compatible inference endpoint (e.g., Ollama or vLLM). All LLM fallback calls hit `{ROUTER_URL}/chat/completions`.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. No chain-of-thought, no explanation—just the tier label.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |
| `heartbeat_ops.py` | Service heartbeat monitoring |

These modules are invoked by the kanban runner after a prompt has been classified and dispatched to the appropriate model tier. The tools are model-agnostic—they operate on the filesystem, git repos, and network state regardless of which model initiated the call.

## Deployment & Wiring

### Deploy Playbooks

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks stored in `homelab-iac/`:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` with these parameters:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Runtime**: Python virtual environment at `/opt/raphael-mapper/venv`

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions a Python venv, and installs mapper dependencies.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

The playbook installs system packages via `apt`, sets up the Piper TTS engine, and configures the Raphael TTS pipeline for speech synthesis tasks.

### AI Master Deployment (`deploy_ai_master.yml`)

Deploys the core AI master service with a systemd unit file. The playbook copies the systemd unit to the appropriate path and enables the service. This is the primary inference orchestrator that the router triage dispatches to after classification.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Raphael TTS | `thinkpad-p53` | (dynamic) |
| AI Master | (varies) | (config-driven) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TTS** — Text-to-Speech. Converting written text into spoken audio output.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used for static analysis and mapping.
- **RCA** — Root Cause Analysis. A systematic process for identifying the underlying cause of a fault or failure.
-

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:39 AM EST.*
