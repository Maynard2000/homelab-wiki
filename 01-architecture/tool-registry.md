# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, multi-file surgery, Ansible, systemd | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known infrastructure targets (hostnames, file extensions), it's classified CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The LLM fallback payload is hardcoded with:

- **Model:** `qwen2.5-3b-instruct`
- **Temperature:** `0.0` (deterministic)
- **Max tokens:** `6` (only needs a single word)
- **Prompt truncation:** User input is capped at 500 characters for the fallback call

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` serves a specific operational domain:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/create files on target hosts |
| `git_ops.py` | Clone, pull, commit, push operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating and validation |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture planning and review |
| `contract_ops.py` | Contract and interface validation |

### Guardrails

- **No external dependencies** in triage — only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The LLM fallback has a hard 2.5-second timeout; failures silently fall through to the keyword-based final fallback.
- **Deterministic classification** — Temperature 0.0 ensures reproducible routing decisions.
- **Prompt length cap** — Input is truncated to 500 chars for the LLM call to prevent token overflow.

## Deployment & Wiring

### Service Deployment

Raphael components are deployed via Ansible playbooks across the homelab fleet:

| Component | Host | Port | Install Dir |
|-----------|------|------|-------------|
| AST Repo & Web Contract Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| TTS Server & Pipeline | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master (systemd unit) | Per inventory | — | Per playbook |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory:** `/opt/raphael-mapper` (mode `0755`)
- **Python venv:** Created at `/opt/raphael-mapper/venv`
- **Service port:** `8003`
- **Privilege escalation:** `become: true`

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user` override)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### AI Master (`deploy_ai_master.yml`)

Deploys the AI Master service with a systemd unit file copied to the target host. The playbook manages the full lifecycle from package installation through service registration.

### Network Wiring

The router triage module communicates with the local inference endpoint via `ROUTER_URL` (configured in `config.py`). The `/chat/completions` endpoint follows an OpenAI-compatible API format, accepting JSON payloads with `model`, `messages`, `max_tokens`, and `temperature` fields.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of a fault |
| **LL

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:15 PM EST.*
