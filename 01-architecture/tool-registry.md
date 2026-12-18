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

The classifier runs a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥601 → STRATEGY.
2. **Strategy keyword scan** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, *systemd* force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Words like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *restart* force CODE.
5. **Local model fallback** — A JSON payload is POSTed to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier word. Timeout is 2.5 seconds.
6. **Hard fallback** — If the model call fails, the strategy keyword list is re-checked; anything matching goes STRATEGY, everything else defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

- **`ROUTER_URL`** — Base URL of the local inference endpoint (e.g., an Ollama or vLLM server). All fallback classification calls hit `{ROUTER_URL}/chat/completions`.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/ownership verification |
| `replay_gate.py` | Replay safety gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Liveness/heartbeat checks |

These tools are invoked by the routed model after triage assigns the tier. The CODE tier typically uses `file_ops`, `git_ops`, and `trace_ops`; the STRATEGY tier draws on `architect_ops`, `rca_ops`, and `contract_ops`.

## Deployment & Wiring

### Service Deployments

The homelab uses Ansible playbooks to deploy Raphael-related services across multiple nodes. Each service runs under a dedicated system user with its own systemd unit.

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory:** `/opt/raphael-mapper` (mode `0755`)
- **Port:** `8003`
- **Runtime:** Python virtual environment created at `/opt/raphael-mapper/venv`
- **Systemd unit:** Deployed via `ansible.builtin.copy` to the systemd directory

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **Service user:** `maynard` (or `ansible_user`)
- **Install directories:** `/opt/raphael-tts` (TTS pipeline), `/opt/piper` (Piper voice engine)
- **Voice model:** `en_US-amy-medium` (ONNX format, downloaded from HuggingFace)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice assets:** ONNX model and JSON config fetched via base64-encoded URLs from `huggingface.co/rhasspy/piper-voices`

### AI Master Deployment (`deploy_ai_master.yml`)

The AI master service is deployed with a systemd unit file copied into place via Ansible. This is the primary inference endpoint that `ROUTER_URL` points to for triage fallback calls.

### Port & Network Summary

| Service | Port | Protocol |
|---------|------|----------|
| AST Mapper | 8003 | HTTP |
| Inference (ROUTER_URL) | varies | HTTP |

All services run as `become: true` (root) during deployment but execute under their dedicated system users at runtime.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TTS** — Text-to-Speech. Converting written text into spoken audio. The Raphael TTS server uses the Piper engine to generate speech.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used by the AST Mapper for code analysis.
- **RCA** — Root Cause Analysis. A systematic process for identifying the underlying cause of a fault or problem

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:46 PM EST.*
