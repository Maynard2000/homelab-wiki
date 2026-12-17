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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
3. **Short-prompt heuristic** — If ≤4 words and no known host/file target, default to CHAT.
4. **Tool keyword triggers** — `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, etc. → CODE.
5. **Fallback LLM call** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. Parses the response for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, re-checks strategy triggers; defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

- **`ROUTER_URL`** (from `config.py`) — The base URL of the local inference endpoint (e.g., an Ollama or vLLM server). All fallback classification calls POST to `{ROUTER_URL}/chat/completions`.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/ownership verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in triage — only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The fallback LLM call has a hard 2.5-second timeout; failure falls through to keyword-based defaults.
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible classification from the small model.
- **Length-based escalation** — Prompts ≥601 characters auto-escalate to STRATEGY, preventing long architectural discussions from being mishandled by smaller models.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple hosts using dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### Raphael AST Repo & Web Contract Mapper (`orin-nano`)

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Virtual environment:** Python 3 venv at `/opt/raphael-mapper/venv`
- **Service port:** `8003`
- **Systemd unit:** Managed via `ansible.builtin.copy` to the systemd unit directory

### Raphael TTS Server (`thinkpad-p53`)

- **Install directories:** `/opt/raphael-tts` (TTS pipeline), `/opt/piper` (Piper voice engine)
- **Voice model:** `en_US-amy-medium` (ONNX format, downloaded from HuggingFace)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User:** Defaults to `ansible_user` or `maynard`

### Router Triage Wiring

The triage module runs as part of the request pipeline. It does not run as a standalone service—it is imported by the dispatcher layer. The `ROUTER_URL` must point to a reachable inference endpoint serving `qwen2.5-3b-instruct` (typically via an OpenAI-compatible API). No systemd unit, no dedicated port—the triage is a library call within the main Raphael application process.

### Playbook Execution Order

For a full Raphael stack deployment:

1. Deploy the inference endpoint (Ollama/vLLM) serving `qwen2.5-3b-instruct`.
2. Deploy `ai-master` via `deploy_ai_master.yml`.
3. Deploy the mapper on `orin-nano` via `deploy_mapper.yml`.
4. Deploy TTS on `thinkpad-p53` via `deploy_raphael_tts_ubuntu.yml`.
5. The kanban runner and tool modules are deployed as part of the main Raphael application bundle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:37 AM EST.*
