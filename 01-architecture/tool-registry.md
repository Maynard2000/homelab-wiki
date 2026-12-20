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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files |
| `git_ops.py` | Git operations (commit, push, diff) |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Health and heartbeat checks |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Prompt truncation** — The fallback LLM call truncates input to 500 characters (`p[:500]`) to bound latency.
- **Timeout enforcement** — The `urlopen` call uses a 2.5-second timeout; any exception falls through to the hard fallback.
- **Deterministic output** — `max_tokens: 6` and `temperature: 0.0` ensure the fallback model returns a single classification word.

## Deployment & Wiring

### Ports & Hosts

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | Raphael AST Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server | (default) |

### Ansible Playbooks

Deployment is managed through dedicated Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. The service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on a configurable target worker (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded Hugging Face URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

The AI Master deployment (`deploy_ai_master.yml`) copies a systemd unit file to the target host, ensuring the service starts on boot and restarts on failure. The TTS and Mapper services follow the same pattern: dedicated system user, virtual environment, and systemd-managed process lifecycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the structure of code, used for static analysis and mapping. |
| **RCA** | Root Cause Analysis — a method of problem decomposition to identify the fundamental cause of a fault. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and classify language. |
| **DNS** | Domain Name System — the internet's directory that maps domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The default init system and service manager on most Linux distributions; manages service lifecycle (start, stop, restart, boot-time activation). |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across remote hosts over SSH. |
| **Piper** | A fast, local neural text-to-speech system designed for embedded and edge hardware.

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:02 PM EST.*
