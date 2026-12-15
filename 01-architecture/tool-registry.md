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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` route to STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
6. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word. The request payload is minimal:

```python
{
  "model": "qwen2.5-3b-instruct",
  "messages": [system, user],
  "max_tokens": 6,
  "temperature": 0.0
}
```

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/ownership verification |
| `replay_gate.py` | Replay and idempotency gating |
| `state_lock.py` | Prevent concurrent state mutations |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |

### Guardrails

- **No external HTTP calls** in triage—only `urllib` to the local `ROUTER_URL`.
- **Timeout cap** of 2.5 seconds on the LLM fallback call.
- **Deterministic fallback**—if the model is unreachable, the function never blocks; it falls through to keyword re-check and defaults to CODE.
- **State locking** (`state_lock.py`) prevents race conditions when multiple agents operate on the same kanban card.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution of tool calls.

## Deployment & Wiring

### Deploy Playbooks

The Raphael ecosystem uses Ansible playbooks for deployment across homelab nodes:

| Playbook | Target Host | Port |
|----------|-------------|------|
| `deploy_mapper.yml` | `orin-nano` | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | — |
| `deploy_ai_master.yml` | (master node) | — |

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via `deploy_mapper.yml`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Runtime**: Python virtual environment at `/opt/raphael-mapper/venv`
- **Service name**: `raphael-mapper` (systemd unit)

### Raphael TTS Server

Deployed on `thinkpad-p53` via `deploy_raphael_tts_ubuntu.yml`:

- **Install directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium`
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: defaults to `maynard` (or `ansible_user`)

### AI Master Deployment

`deploy_ai_master.yml` handles the core AI orchestration node, deploying the systemd unit and associated services.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Router Triage (inference) | local | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLA (Three-Layer Architecture)** — The CHAT/CODE/STRATEGY tier model that classifies every prompt before routing.
- **RCA (Root Cause Analysis)** — A diagnostic workflow module (`rca_ops.py`) for systematic fault investigation.
- **AST (Abstract Syntax Tree)** — A structural representation of source code used by the Raphael Mapper for code-aware operations.
- **TTS (Text-to-Speech)** — The Raphael TTS pipeline using Piper for voice synthesis.
- **LLM (Large Language Model)** — The AI models (3B, 14B, 3

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:56 AM EST.*
