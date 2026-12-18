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
2. **Strategy keyword triggers** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, *systemd* force STRATEGY.
3. **Short-prompt CHAT gate** — Prompts ≤4 words with no known host/file target default to CHAT.
4. **Tool keyword triggers** — Words like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *log*, *restart* route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` with a strict one-word classification system prompt, `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the classifier re-checks strategy triggers; otherwise it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, max 6 tokens, temperature 0.0, prompt truncated to 500 characters. This keeps the fallback cheap and fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and list files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay-attack gating and idempotency checks.
- **`state_lock.py`** — Distributed state locking to prevent concurrent mutations.
- **`architect_ops.py`** — High-level architecture planning and diagram generation.
- **`contract_ops.py`** — Service contract validation and enforcement.
- **`heartbeat_ops.py`** — Node health monitoring and heartbeat reporting.

### Guardrail Principles

- **Single-tier assignment** — Every prompt maps to exactly one tier; no multi-tier fan-out.
- **Deterministic overrides** — `@mention` tags and keyword triggers are evaluated before any LLM call, ensuring predictable routing for common patterns.
- **Fail-safe defaults** — If the LLM fallback times out or errors, the system falls back to keyword matching, then to CODE as the safest default.
- **Minimal dependencies** — The triage module uses only `json` and `urllib.request` from the standard library, avoiding pip installs and reducing attack surface.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as a systemd service named `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, handling the core orchestration layer.

### Systemd Integration

Each deployed service runs under its own systemd unit. The mapper service (`raphael-mapper`) runs as the `raphael` system user with `/usr/sbin/nologin` shell, ensuring no interactive login is possible. The TTS pipeline runs under the deploy user (default: `maynard`). Both services are configured to start on boot and restart on failure.

### Wiring Summary

1. Incoming prompts hit the router triage endpoint.
2. `router_triage.py` classifies the prompt into CHAT, CODE, or STRATEGY.
3. The classified prompt is dispatched to the appropriate model endpoint.
4. If the prompt requires tool execution, the corresponding Kanban tool module is invoked.
5. Results are returned through the original request channel.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **LLM** | Large Language Model — an AI model trained on massive text data to

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:47 AM EST.*
