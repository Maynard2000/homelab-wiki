# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

### Triage Decision Flow

The `classify_tier()` function follows a strict waterfall:

1. **Explicit `@mention` override** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to the `ROUTER_URL` endpoint using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the model call fails or returns no match, the function re-checks strategy triggers; defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key configuration constants:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| `max_tokens` | 6 | Limits triage response size |
| `temperature` | 0.0 | Deterministic classification |
| `timeout` | 2.5s | Hard latency ceiling |
| Prompt truncation | 500 chars | Keeps payload small |

### Kanban Tool Modules

The tool modules under `ee-kanban-runner/app/tools/` provide the executable layer:

- **`file_ops.py`** — Read, write, and manipulate files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and branch management.
- **`rca_ops.py`** — Root-cause analysis workflows for diagnosing failures.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Ensures idempotent replay of operations.
- **`state_lock.py`** — Prevents concurrent conflicting state mutations.

### Guardrails

The registry enforces several guardrails:

- **Single-tier assignment** — Every prompt maps to exactly one tier; no multi-tier fan-out at triage.
- **Mention override precedence** — Explicit `@` mentions always win over keyword heuristics.
- **Length-based escalation** — Prompts ≥ 601 characters auto-escalate to STRATEGY, reflecting the assumption that long prompts require deeper reasoning.
- **Deterministic fallback** — Temperature 0.0 on the triage model ensures reproducible classification.
- **Timeout hard cap** — The 2.5-second timeout prevents triage from becoming a bottleneck; on failure, the system falls through to keyword-based defaults.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Raphael TTS | `thinkpad-p53` | Default |
| AI Master | Per playbook | Per unit |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` with `/usr/sbin/nologin`, sets up `/opt/raphael-mapper`, creates a Python venv, and installs mapper dependencies. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a configurable worker (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file copied to the target host.

### Systemd Integration

Each deployed service runs as a systemd unit. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd directory. The TTS and Mapper services follow the same pattern: dedicated system user, isolated install directory under `/opt/`, Python virtual environment, and a systemd service definition for lifecycle management.

### Wiring Summary

All Raphael services follow a consistent deployment pattern: Ansible playbook → system user creation → `/opt/` install directory → Python venv → dependency install → systemd unit registration. The router triage module itself is lightweight enough to run inline within the dispatch layer without its own systemd unit, relying on the local inference endpoint being available at `ROUTER_URL`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis. |
| **CHAT** | Routing tier for simple conversational prompts; targets the smallest model. |
| **CODE** | Routing tier for single-file scripts, tool lookups, and operational tasks. |
| **DNS** | Domain Name System — translates domain names to IP addresses. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation. |
| **JSON

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:15 PM EST.*
