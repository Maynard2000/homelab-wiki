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

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Terms like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers; if none match, it defaults to **CODE**.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, create, delete files |
| `git_ops.py` | Clone, commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation ops |

### Guardrails

- **No external API calls** in triage — only `urllib` to the local endpoint.
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible classification.
- **Timeout enforcement** — 2.5-second hard timeout on the LLM call prevents pipeline stalls.
- **Default-to-CODE** — If all else fails, the system routes to CODE rather than STRATEGY, keeping the blast radius small.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem is deployed across multiple nodes using Ansible playbooks from `homelab-iac/`:

| Playbook | Target Host | Port | Service |
|----------|------------|------|---------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | raphael-mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | — | raphael-tts |
| `deploy_ai_master.yml` | (varies) | — | ai-master |

### deploy_mapper.yml (Raphael AST Repo & Web Contract Mapper)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Tasks:** Creates system user, install directory, Python venv, installs mapper dependencies, deploys systemd unit.

### deploy_raphael_tts_ubuntu.yml (Raphael TTS Server)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **Install directory:** `/opt/raphael-tts`
- **Piper directory:** `/opt/piper`
- **Voice model:** `en_US-amy-medium`
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice ONNX model** downloaded from HuggingFace (`rhasppy/piper-voices`).

### Systemd Integration

Services are managed via systemd units deployed by the Ansible playbooks. The `deploy_ai_master.yml` playbook copies the systemd unit file to the target host. Each service runs under a dedicated non-root user with minimal filesystem permissions.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| raphael-mapper | `orin-nano` | 8003 |
| raphael-tts | `thinkpad-p53` | (default) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **CHT/CODE/STRATEGY** | The three routing tiers: conversational chat, code execution, and high-level strategy |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — technique combining search with LLM generation |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:38 AM EST.*
