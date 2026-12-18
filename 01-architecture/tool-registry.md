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
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — Prompts ≤4 words with no known host or file-extension target default to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — If still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.
6. **Hard fallback** — On any exception or empty response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

- **`ROUTER_URL`** (from `config.py`) — Base URL of the local OpenAI-compatible inference endpoint. The triage POST targets `{ROUTER_URL}/chat/completions`.

The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay safety gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in triage — only `json` and `urllib.request` from the standard library.
- **Timeout cap** — The LLM fallback call uses a 2.5-second timeout; failure falls through to the hard-coded keyword fallback.
- **Prompt truncation** — User input is capped at 500 characters for the fallback model call.
- **Deterministic inference** — `temperature: 0.0` and `max_tokens: 6` ensure the fallback model produces a single-word, repeatable classification.

## Deployment & Wiring

### Deploy Playbooks

The homelab uses Ansible playbooks to deploy Raphael services across nodes:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`)
- **Install dir:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install directory → provisions Python venv → installs mapper dependencies → deploys systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user`)
- **Install dirs:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System deps:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice assets:** Downloaded from HuggingFace (`rhasspy/piper-voices`) via base64-encoded URLs.

### AI Master (`deploy_ai_master.yml`)

Deploys the primary AI orchestration service with a systemd unit file copied to the target node.

### Systemd Integration

All Raphael services run as systemd-managed processes under dedicated system users, ensuring automatic restart on failure and clean isolation between services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. The homelab uses Piper TTS with ONNX voice models. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **ONNX** | Open Neural Network Exchange — an open format for

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:48 AM EST.*
