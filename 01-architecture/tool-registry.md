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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the [LLM](/glossary#llm) call fails or returns an unrecognized word, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | State locking for concurrent tasks |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and management |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic fallback** — `temperature: 0.0` ensures the triage model produces reproducible classifications.
- **Timeout enforcement** — The 2.5-second timeout prevents triage from blocking the pipeline if the inference endpoint is slow or unavailable.
- **Graceful degradation** — If the LLM fallback fails entirely, the function falls through to keyword-based defaults rather than erroring.

## Deployment & Wiring

### Ansible Playbooks

The Raphael ecosystem is deployed via Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Key details:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home directory)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Steps**: Creates system user → creates install directory → sets up Python venv → installs mapper dependencies

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on a compute node (defaults to `thinkpad-p53`):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file copied to the target host. This is the primary orchestration service that consumes triage results and dispatches to the appropriate model.

### Network Wiring

The router triage module communicates with the local inference endpoint via `ROUTER_URL` (configured in `config.py`). The endpoint exposes an OpenAI-compatible `/chat/completions` interface. The mapper service listens on port `8003` on `orin-nano`. All services run under dedicated system users with minimal privileges.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **CHAT** | Routing tier for simple conversational prompts; targets the smallest/fastest model |
| **CODE** | Routing tier for single-file scripts, tool lookups, and operational commands |
| **STRATEGY** | Routing tier for architecture, multi-file changes, and system-level planning |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **LLM** | Large Language Model — the AI model used for text generation and classification |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG**

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:47 PM EST.*
