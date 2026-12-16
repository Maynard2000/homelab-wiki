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

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the strategy keyword list is re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded with model `qwen2.5-3b-instruct`, `max_tokens: 6`, and `temperature: 0.0` for deterministic single-word classification. The request timeout is 2.5 seconds.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and manipulate files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and branch management.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Execution trace capture and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay protection and idempotency gating.
- **`state_lock.py`** — Distributed state locking to prevent concurrent mutations.
- **`architect_ops.py`** — High-level architecture planning operations.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Service health and heartbeat monitoring.

### Guardrails

The system enforces several guardrails:

- **Single-tier assignment** — Every prompt resolves to exactly one tier; no multi-tier fan-out at triage.
- **Prompt truncation** — LLM fallback receives at most 500 characters; full prompt length is not sent to the classifier.
- **Deterministic fallback** — If the LLM is unreachable, the system falls back to keyword matching with STRATEGY as the final default, preventing silent drops.
- **State locking** — `state_lock.py` prevents concurrent tool execution conflicts across agents.
- **Replay gating** — `replay_gate.py` ensures idempotent execution of tool calls.

## Deployment & Wiring

### Service Deployments

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

### Raphael AST Mapper (`deploy_mapper.yml`)

Deployed on `orin-nano` as a systemd service named `raphael-mapper`. The playbook:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper dependencies and configures the service on port **8003**.
- Runs under the `raphael` service user with `become: true`.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deployed on Ubuntu compute nodes (default target: `thinkpad-p53`). The playbook:

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the Piper voice model `en_US-amy-medium` (ONNX + JSON config) from HuggingFace.
- Runs under the `maynard` user (configurable via `ansible_user`).

### AI Master Deployment (`deploy_ai_master.yml`)

The AI master service is deployed with a systemd unit file, ensuring the core orchestration layer starts on boot and restarts on failure.

### Network Wiring

- The router triage module communicates with the local inference endpoint via `ROUTER_URL` (configured in `config.py`), using standard HTTP POST to `/chat/completions`.
- The AST Mapper listens on port **8003** on `orin-nano`.
- The TTS pipeline uses Piper for text-to-speech synthesis with the `en_US-amy-medium` voice model.
- All deployments use Ansible with `become: true` for privilege escalation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:52 PM EST.*
