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

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — A truncated (500-char) prompt is sent to `qwen2.5-3b-instruct` via the local `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.
6. **Hard fallback** — If the LLM call fails or returns nothing parseable, the strategy keyword list is re-checked; anything matching goes STRATEGY, everything else defaults to CODE.

## Configuration & Components

### Router Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage payload is a standard OpenAI-compatible chat completion request:

| Setting | Value | Purpose |
|---------|-------|---------|
| Model | `qwen2.5-3b-instruct` | Lightweight local classifier |
| `max_tokens` | `6` | Only needs one word back |
| `temperature` | `0.0` | Deterministic classification |
| Timeout | `2.5 s` | Hard cap on triage latency |

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call post-routing:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/list operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Prompt truncation** at 500 characters before LLM fallback prevents token blowout.
- **Deterministic output** enforced via `temperature: 0.0` and a system prompt that demands a single-word reply.
- **Graceful degradation**: if the LLM is unreachable, the keyword-based fallback still produces a valid tier.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | `8003` |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| AI Master (systemd) | per playbook | varies |

### Ansible Playbooks

Three key playbooks handle deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the AST/Web Contract Mapper as the `raphael-mapper` systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file copied to the target host.

### Systemd Integration

All services run under dedicated system users with `Type=notify` or standard `Type=simple` systemd units. The mapper service user is created with `shell: /usr/sbin/nologin` and `create_home: false` for minimal attack surface.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — feeding retrieved documents into an LLM prompt to ground its answers. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **LLM** | Large Language Model — the AI model that generates text responses. |
| **RCA** | Root-Cause Analysis — systematically identifying the underlying cause of a fault. |
| **Kanban** | A visual workflow management method; here it refers to the task-runner framework that dispatches tool calls. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Piper** | A fast, local neural TTS engine

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:10 PM EST.*
