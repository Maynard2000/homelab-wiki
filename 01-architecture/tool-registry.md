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
| CHAT | Greetings, `@router`, `@3b`, short msgs ≤4 words | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git/file ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd".
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log", "restart", etc. → CODE.
5. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. Parses the response for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unrecognised word, defaults to STRATEGY if strategy triggers are present, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

Key design choices:

- **No external dependencies** — Uses only `json` and `urllib.request` from the standard library.
- **Timeout of 2.5 seconds** — Prevents triage from becoming a bottleneck.
- **Prompt truncation** — Only the first 500 characters are sent to the fallback model, keeping inference fast.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure consistent, parseable results.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay and idempotency gating |
| `state_lock.py` | State locking for concurrent tasks |
| `architect_ops.py` | Architecture and design operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Service heartbeat and health checks |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Hostname (`IP`) | Role |
|------------------|------|
| `orin-nano` | AST Repo & Web Contract Mapper (port 8003) |
| `thinkpad-p53` | TTS Server & Pipeline (Piper voice) |
| Various workers | AI master services (systemd-managed) |

## Deployment & Wiring

### Raphael AST Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd service:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Runtime:** Python virtual environment at `/opt/raphael-mapper/venv`
- **Service name:** `raphael-mapper`

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions a Python venv, and installs dependencies.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys to the Ubuntu compute node (default: `thinkpad-p53`):

- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User:** Runs under `ansible_user` (default: `maynard`)

### AI Master Service (`deploy_ai_master.yml`)

Deploys the core AI master service as a systemd unit. The playbook copies the systemd unit file to the target host and enables the service.

### Port Summary

| Service | Port | Host |
|---------|------|------|
| AST Mapper | 8003 | `orin-nano` |
| TTS Server | (default) | `thinkpad-p53` |
| AI Master | (systemd) | Worker nodes |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and transformation. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM responses with retrieved context from documents. |
| **LLM** | Large Language Model — AI model capable of understanding and generating text. |
| **DNS** | Domain Name System — the internet's phonebook mapping domain names to IP addresses. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:16 PM EST.*
