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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, *systemd* force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Words like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *log*, *restart* force CODE.
5. **LLM fallback** — A JSON payload is sent to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns nothing useful, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture diagram & plan ops |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Node heartbeat & health monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic fallback** — If the model fails, the function never crashes; it falls through to a keyword re-check and defaults to CODE.
- **Prompt truncation** — Input is capped at 500 characters for the LLM call; the full prompt is only used for keyword matching.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple hosts using dedicated Ansible playbooks:

| Playbook | Target Host | Port | Service Name |
|----------|-------------|------|--------------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | `raphael-mapper` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — | `raphael-tts` |
| `deploy_ai_master.yml` | Varies | — | `ai-master` |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Setup:** Creates a Python venv at `/opt/raphael-mapper/venv`, installs mapper dependencies, and registers a systemd unit.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **Install directory:** `/opt/raphael-tts`
- **Piper directory:** `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### AI Master (`deploy_ai_master.yml`)

Deploys the primary AI orchestration service with a systemd unit file copied to the target host.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Raphael TTS | `thinkpad-p53` | (dynamic) |
| AI Master | varies | (varies) |

All services run under dedicated system users with `become: true` privilege escalation. The Ansible playbooks handle user creation, directory setup, venv provisioning, dependency installation, and systemd unit registration in a single idempotent run.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for analysis and transformation. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:07 PM EST.*
