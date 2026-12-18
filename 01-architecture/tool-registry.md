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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is 2.5 seconds.
6. **Hard fallback** — If the LLM call fails, the strategy keyword list is re-checked; anything matching goes STRATEGY, everything else defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Prompts are truncated to 500 characters before sending to the LLM fallback.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory contains the executable tool suite. Recent changes touch three modules:

- **`architect_ops.py`** — Architect-level operations for system design and multi-file surgery.
- **`dom_verify.py`** — Domain verification tooling for validating DNS, TLS, and service reachability.
- **`project_rag.py`** — Project-scoped RAG (Retrieval-Augmented Generation) lookups, enabling agents to query project-specific knowledge bases.

These modules are invoked by the AI agent runtime after triage has classified and dispatched the prompt. Each module exposes Python functions that the agent framework calls directly—no HTTP layer between agent and tool.

### Guardrails

The registry enforces several implicit guardrails:

- **Single-tier assignment** — Every prompt maps to exactly one tier; no multi-tier fan-out.
- **Deterministic overrides** — `@mention` tags and keyword triggers are evaluated before any LLM call, ensuring predictable routing for known patterns.
- **Fail-safe defaults** — If the LLM fallback times out or errors, the system falls back to keyword matching rather than rejecting the prompt.
- **Token budget** — The fallback LLM call is capped at 6 tokens, preventing runaway inference on classification tasks.

## Deployment & Wiring

### Raphael Service Deployments

The homelab deploys Raphael-related services via Ansible playbooks targeting specific nodes:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd service named `raphael-mapper`. The playbook:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Creates `/opt/raphael-mapper` owned by `raphael`.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs mapper Python dependencies.
- Configures a systemd unit for the service on port **8003**.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable). The playbook:

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up the Raphael TTS directory at `/opt/raphael-tts` and Piper at `/opt/piper`.
- Downloads the `en_US-amy-medium` voice model (ONNX format) from HuggingFace.
- Runs under the `maynard` user (configurable via `ansible_user`).

### AI Master Deployment (`deploy_ai_master.yml`)

The master AI deployment playbook includes systemd unit configuration, copying unit files to the appropriate Ansible-fact-derived path. This orchestrates the core AI inference stack that the router triage depends on.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Inference (local) | Configured via `ROUTER_URL` | HTTP (OpenAI-compatible) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook that translates domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on text that can generate, classify, and reason about language. |
| **ONNX

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:36 PM EST.*
