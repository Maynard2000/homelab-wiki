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

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers; if none match, it defaults to **CODE**.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay safety gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request`.
- **Timeout cap** of 2.5 seconds on the LLM fallback call.
- **Deterministic fallback** — if the LLM is unreachable, the system never blocks; it resolves to STRATEGY or CODE based on keyword presence.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from conflicting.
- **Replay gating** (`replay_gate.py`) ensures destructive operations aren't re-executed unintentionally.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python venv.
- Runs as a systemd service named `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`):
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with voice model `en_US-amy-medium`.
- Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.

**`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, ensuring the core orchestration layer runs as a persistent service.

### Systemd Integration

All deployed services use systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd path and enables the service. Each service runs under a dedicated non-root user for security isolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **AST** | Abstract Syntax Tree — a structural representation of source code used for analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **LLM** | Large Language Model — the AI model class powering inference |
| **RCA** | Root-Cause Analysis — systematic identification of a problem's origin |
| **TLC** | Tender Loving Care (contextual) — not used here; see TLA |
| **TLA** | Three-Letter Acronym — the format used in this section |
| **Kanban** | A visual workflow management method; here, the task execution framework |
| **Guardrails** | Safety constraints that prevent AI agents from taking unintended actions |
| **Triage** | Rapid classification/prioritization of incoming requests |
| **Systemd** | Linux init system and service manager |
| **Ansible** | An automation tool for provisioning and configuration management |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:16 AM EST.*
