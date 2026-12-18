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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, *systemd* force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE scan** — Keywords like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *log*, *restart* route to CODE.
5. **LLM fallback** — A JSON payload is sent to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for the first matching tier word.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the strategy keyword list is re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and list files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay-attack gating and idempotency enforcement.
- **`state_lock.py`** — Distributed state locking to prevent concurrent mutations.
- **`architect_ops.py`** — High-level architecture planning and diagram generation.
- **`contract_ops.py`** — Service contract validation and versioning.
- **`heartbeat_ops.py`** — Node health heartbeat monitoring.

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout; failure falls through to the keyword-based default.
- **Prompt truncation** — Input is capped at 500 characters for the LLM call to bound latency.
- **Deterministic fallback** — `temperature: 0.0` ensures the triage model produces reproducible classifications.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Three primary playbooks handle deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. The service runs as `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a configurable worker (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service and installs its systemd unit file.

### Systemd Integration

Each deployed service registers a systemd unit. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd directory. The mapper service runs under the dedicated `raphael` system user with no login shell, following least-privilege conventions.

### Wiring Summary

1. Incoming prompts hit the router endpoint.
2. `router_triage.py` classifies the prompt into CHAT, CODE, or STRATEGY.
3. The classified tier determines which model and toolchain handles the request.
4. Kanban tool modules execute the actual operations on target hosts.
5. Ansible playbooks provision and maintain the infrastructure that these tools run on.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method for identifying the underlying cause of a fault or failure. |
| **DNS** | Domain Name System — the internet's directory that maps domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on large text corpora to generate and understand language.

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:33 AM EST.*
