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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B/35B-class model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the configured `ROUTER_URL` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The JSON payload caps at 6 tokens, making inference near-instantaneous on the 3B model.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can call. Recent changes touched `architect_ops.py` and `rca_ops.py`, keeping the architecture planning and root-cause analysis toolchains current.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated `raphael` system user with a Python venv at `/opt/raphael-mapper/venv`. It serves on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to the Ubuntu compute node (default `thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. The voice model is `en_US-amy-medium` (Piper TTS), downloaded from Hugging Face. The service runs under the `maynard` user account at `/opt/raphael-tts` with Piper binaries at `/opt/piper`.

## Deployment & Wiring

### Ansible Playbooks

All Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user (nologin shell, no home), sets up `/opt/raphael-mapper` with a Python venv, and installs the mapper package.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker` variable), installs apt dependencies, sets up the Piper TTS pipeline with the Amy voice model.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | Configured via `ROUTER_URL` | HTTP (OpenAI-compatible) |

### Systemd Integration

Services run as systemd units managed by Ansible. The mapper service uses a dedicated system user (`raphael`) with `shell: /usr/sbin/nologin` and `create_home: false` for security hardening. The TTS service runs under the operator's user account (`maynard`).

### Guardrails Summary

- **Triage timeout** — 2.5 seconds max on the LLM fallback call.
- **Token cap** — 6 tokens for triage classification, 500 chars prompt truncation.
- **Deterministic fallback** — If the LLM is unreachable, the function falls back to keyword matching and defaults to CODE tier.
- **No external dependencies** — Triage uses only `urllib.request` and `json` from the standard library.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents before generating a response |
| **Triage** | Rapid classification/prioritization of incoming requests to the right handler |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **Systemd** | The init system and service manager on

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:12 AM EST.*
