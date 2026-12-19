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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the strategy triggers are re-checked; anything remaining defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission, and the HTTP timeout is capped at 2.5 seconds.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and manage files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Execution trace capture and replay.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Gating logic to prevent duplicate or stale replays.
- **`state_lock.py`** — Prevents concurrent conflicting operations.
- **`architect_ops.py`** — High-level architecture planning actions.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Health-check and heartbeat monitoring.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) runs as a systemd service under the `raphael` system user, installed to `/opt/raphael-mapper` with its own Python venv. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `/opt/raphael-tts` with Piper voice synthesis using the `en_US-amy-medium` model, alongside dependencies like `ffmpeg`, `yt-dlp`, and `espeak-ng`.

## Deployment & Wiring

### Ansible Playbooks

All Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user (nologin shell, no home), sets up `/opt/raphael-mapper` with a Python venv, and registers a systemd unit on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets a configurable worker (defaults to `thinkpad-p53`), installs system packages via `apt`, sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the Amy voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each service runs as a dedicated systemd unit. The deploy playbooks use `ansible.builtin.copy` to place unit files and `become: true` for root-level operations. The `raphael` service user is created as a system account with `/usr/sbin/nologin` shell and `create_home: false` for security hardening.

### Port Assignments

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | (via `ROUTER_URL`) | HTTP |

The router triage module communicates exclusively over HTTP POST to the `ROUTER_URL` endpoint using `urllib.request`—no external HTTP libraries are required.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used by the Raphael AST Mapper for code analysis.
- **CHAT** — The routing tier for simple conversational prompts (greetings, acknowledgments). Handled by the smallest model.
- **CODE** — The routing tier for single-file scripts, tool lookups, git operations, and status checks. Handled by a mid-size model.
- **DNS** — Domain Name System. The protocol that translates domain names to IP addresses; verified by `dom_verify.py`.
- **GPU** — Graphics Processing Unit. Hardware accelerator referenced in tool triggers for hardware

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:15 AM EST.*
