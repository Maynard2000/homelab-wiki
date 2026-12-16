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

## Configuration & Components

### Router Triage Decision Layers

The `classify_tier()` function in `router_triage.py` applies a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the model call fails or returns an unrecognised word, the function re-checks strategy triggers; otherwise it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call after routing. Key modules:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/list files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | High-level architecture queries |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Guardrails

- **No external HTTP calls** from triage—only `urllib` to the local inference endpoint.
- **Deterministic fallback** — `temperature: 0.0` ensures the triage model never hallucinates a tier.
- **Prompt truncation** — Only the first 500 characters of the user prompt are sent to the triage model, bounding latency and token cost.
- **State locking** (`state_lock.py`) prevents concurrent tool invocations from corrupting shared state.
- **Replay gating** (`replay_gate.py`) blocks duplicate or stale command replays.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs under `become: true` with service name `raphael-mapper`.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a configurable worker (default `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file copied to the target host.

### Systemd Integration

Each deployed service registers a systemd unit. The `deploy_ai_master.yml` playbook copies the unit file to the standard systemd path. The mapper service runs as user `raphael` with `system: true` and `shell: /usr/sbin/nologin` for security isolation.

### Wiring Summary

All playbooks use `become: true` for privilege escalation. The TTS playbook accepts a `target_worker` variable for flexible host targeting. The mapper playbook is hardcoded to `orin-nano`. Both create dedicated directories under `/opt/` and use Python virtual environments to isolate dependencies from the system Python.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **RCA** | Root-Cause Analysis — the process of identifying the underlying reason for a fault or failure. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **DNS** | Domain Name System — the internet's phonebook that maps domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The default init system and service manager on most Linux distributions; manages how services start, stop, and restart. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to run on remote hosts. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Triage** | Rapidly assessing and categorising a request to determine the appropriate handling path. |
| **`

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:07 PM EST.*
