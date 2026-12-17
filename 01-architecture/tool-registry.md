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

## Configuration & Components

### Router Triage Decision Layers

`router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters are auto-classified as STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns nothing parseable, the strategy triggers are re-checked; otherwise the default is CODE.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |
| `heartbeat_ops.py` | Heartbeat monitoring and reporting |

### Key Config Values

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.
- **Timeout** — The `urllib.request.urlopen` call uses a 2.5-second timeout to keep latency bounded.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |

### Ansible Playbooks

Three playbooks in `homelab-iac/` handle deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, builds a Python venv, and installs dependencies. Service name: `raphael-mapper`, port `8003`.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a configurable worker (default `thinkpad-p53`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and Python tooling. Uses the `en_US-amy-medium` Piper voice model downloaded from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Services are managed via systemd units. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. The `deploy_mapper.yml` playbook runs as the `raphael` system user with `/usr/sbin/nologin` shell and `0755` directory permissions.

### Guardrails Summary

- **No external dependencies** in triage — only `urllib` and `json` from the standard library.
- **Deterministic fallback** — If the LLM classifier fails, the system falls back to keyword matching with STRATEGY as the last resort, ensuring no prompt is silently dropped.
- **Tool module isolation** — Each Kanban tool module is self-contained, invoked by the agent after routing, and gated by `replay_gate.py` and `state_lock.py` to prevent duplicate or conflicting executions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the structure of code, used for static analysis and mapping. |
| **RCA** | Root-Cause Analysis — a method of diagnosing the fundamental reason for a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **LLM** | Large Language Model — a machine learning model trained on large text corpora to generate and understand language. |
| **DNS** | Domain Name System — the internet's directory that maps domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages. |
| **systemd** | The default init system and service manager on most Linux distributions; manages daemons and startup. |
| **Kanban** | A visual workflow management method; here it refers to the task-tracking system that drives AI agent tool execution. |
| **Idempotent** | A property of an operation that produces the same result whether run once or multiple times

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:07 PM EST.*
