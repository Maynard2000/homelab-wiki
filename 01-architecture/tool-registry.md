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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model returns exactly one word.
6. **Final fallback** — If the [LLM](/glossary#llm) call fails or returns an unrecognised word, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the classifier to reply with only one word. The user prompt is truncated to 500 characters before submission. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating to prevent duplicate actions |
| `state_lock.py` | State locking for concurrent task safety |
| `architect_ops.py` | Architecture planning and design tasks |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Health-check and heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic output** — `max_tokens: 6` and `temperature: 0.0` prevent hallucinated or verbose classifications.
- **Graceful degradation** — If the LLM is unreachable, the function falls back to keyword matching and defaults to CODE.

## Deployment & Wiring

### Ports & Hosts

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper dependencies and configures the service on port **8003**.
- Runs under `become: true` for root-level file and user management.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a configurable worker (defaults to `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON) from Hugging Face.
- Uses `target_worker` variable for flexible host targeting.

**`deploy_ai_master.yml`** handles the core AI master deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Systemd Integration

Services are managed as systemd units. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. The `service_name` variable (`raphael-mapper`) and `service_user` (`raphael`) ensure proper isolation and privilege separation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis that identifies the fundamental cause of a fault. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-framework compatibility. |
| **LLM** | Large Language Model — a machine learning model trained on large text corpora to generate and understand language. |
| **DNS** | Domain Name System — the internet's directory service that translates domain names to IP addresses. |
| **Triage** | The process of quickly classifying and prioritising incoming requests to determine how

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:01 PM EST.*
