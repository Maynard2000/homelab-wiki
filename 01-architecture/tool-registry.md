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

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — Prompts of ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Local model fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies.
6. **Final fallback** — If the model call fails or returns an unrecognised word, the strategy keyword list is re-checked; anything matching goes STRATEGY, everything else defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

- **`ROUTER_URL`** — Imported from `config.py`, this is the base URL of the local inference endpoint (e.g., an Ollama or vLLM server). The triage call hits `{ROUTER_URL}/chat/completions` using a standard OpenAI-compatible JSON payload.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The response parser scans the returned text for any of these three strings and returns the first match.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat / health checks |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Prompt truncation** — The fallback model call caps input at 500 characters and output at 6 tokens, preventing runaway inference.
- **Deterministic temperature** — `temperature: 0.0` ensures reproducible routing decisions.
- **Graceful degradation** — If the model call times out or errors, the function falls through to keyword-based defaults rather than failing.

## Deployment & Wiring

### Ansible Playbooks

The homelab deploys Raphael-related services via dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | `raphael-mapper` | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | `raphael-tts` | — |
| `deploy_ai_master.yml` | Various | `ai-master` | — |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd service named `raphael-mapper`:

- **Service user**: `raphael` (system user, no login shell, no home directory).
- **Install directory**: `/opt/raphael-mapper`, owned by `raphael:raphael`, mode `0755`.
- **Python venv**: Created at `/opt/raphael-mapper/venv` under the service user.
- **Port**: `8003`.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys a Piper-based text-to-speech pipeline:

- **Install directories**: `/opt/raphael-tts` (TTS server), `/opt/piper` (Piper engine).
- **Voice model**: `en_US-amy-medium` (ONNX format, downloaded from Hugging Face).
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- **Default target**: `thinkpad-p53` (overridable via `target_worker` variable).

### AI Master (`deploy_ai_master.yml`)

Deploys the core AI master service with a systemd unit file. The playbook copies the unit file to the appropriate systemd path and enables the service.

### Router Triage Wiring

The `router_triage.py` module is imported directly by the dispatch layer. It requires:

- `config.py` to be present with `ROUTER_URL` defined.
- A running inference endpoint at that URL serving `qwen2.5-3b-instruct` (or any model compatible with the OpenAI chat completions API).
- No systemd unit of its own—it runs in-process within the dispatch service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:07 PM EST.*
