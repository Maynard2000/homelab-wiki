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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters are forced to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` → STRATEGY.
4. **Short-message CHAT gate** — If ≤4 words and no known hostnames or file extensions present → CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `restart` → CODE.
6. **LLM fallback** — Sends the prompt (truncated to 500 chars) to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6`, `temperature: 0.0`. Parses the response for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns nothing parseable, defaults to STRATEGY if strategy triggers match, otherwise CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, max 6 tokens, temperature 0.0. The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay and idempotency gating |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout cap** of 2.5 seconds on the LLM fallback call prevents blocking.
- **Prompt truncation** at 500 characters for the fallback model keeps inference fast.
- **Deterministic fallback** ensures every prompt resolves to exactly one tier, even on total inference failure.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Three playbooks manage Raphael service deployments:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, installs to `/opt/raphael-mapper`, sets up a Python venv, and configures a systemd unit on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline to `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the `en_US-amy-medium` ONNX voice model from Hugging Face, and sets up the service under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under a non-root system user (`raphael` for the mapper). The playbooks use `become: true` for privilege escalation and create the service user with `/usr/sbin/nologin` shell and no home directory for security hardening.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — an AI model trained on text that can generate, classify, and reason about language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models, enabling cross-platform inference. |
| **RCA** | Root-Cause Analysis — the process of identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **Idempotency** | The property of an operation that can be applied multiple times without changing the result beyond the first application. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Kanban** | A visual task management system using boards and cards to track work items through stages (e.g

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:29 AM EST.*
