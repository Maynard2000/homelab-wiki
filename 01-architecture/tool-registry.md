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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥601 → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns nothing, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads `ROUTER_URL` from `config.py`, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture diagram & plan ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Guardrails

- **No external dependencies** in triage—only `json` and `urllib.request` from the standard library.
- **Timeout ceiling** of 2.5 seconds on the fallback LLM call prevents blocking.
- **Deterministic fallback** ensures every prompt resolves to exactly one tier, even on network failure.
- **Prompt truncation** at 500 characters for the LLM path and 601 characters as a STRATEGY length threshold keep costs bounded.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Inference endpoint | Local node | (ROUTER_URL) |

### Ansible Playbooks

Three key playbooks manage deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as systemd service `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the `en_US-amy-medium` ONNX voice model from HuggingFace, and configures the pipeline at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file, targeting the primary AI orchestration node.

### Systemd Integration

All deployed services run as systemd units under the `raphael` system user. The mapper service (`raphael-mapper`) is configured with `become: true` in Ansible to ensure proper privilege escalation during installation. The TTS pipeline runs under the deploying user's context (default `maynard`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis, mapping, and automated refactoring. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand human language. |
| **Kanban** | A visual task management method; here it refers to the runner system that executes discrete tool-based tasks. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **DNS** | Domain Name System — the internet's directory service that translates domain names to IP addresses

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:42 AM EST.*
