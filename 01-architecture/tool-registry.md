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

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length override** — Prompts ≥601 characters are unconditionally routed to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified as CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — If the LLM call fails or returns no recognizable tier, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single configuration value:

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`, timeout 2.5 seconds. The system prompt instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module invoked by the AI agent after routing. These cover the full operational surface: file I/O, git management, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture planning, contract management, and heartbeat monitoring.

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Hostname (`IP`) | Role | Service |
|-----------------|------|---------|
| `orin-nano` | AST Repo & Web Contract Mapper | `raphael-mapper` on port 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | `raphael-tts` (Piper TTS) |

The mapper deploys to `/opt/raphael-mapper` under a dedicated system user `raphael` with a Python venv. The TTS server deploys to `/opt/raphael-tts` with Piper voice model `en_US-amy-medium`, requiring system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`.

## Deployment & Wiring

### Ansible Playbooks

Three primary playbooks govern deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates the `raphael` system user (`/usr/sbin/nologin`, no home), sets up `/opt/raphael-mapper` with a Python venv, installs mapper dependencies, and configures the `raphael-mapper` systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker` variable). Installs system packages (`ffmpeg`, `yt-dlp`, `espeak-ng`, etc.), sets up `/opt/raphael-tts` and `/opt/piper`, downloads the ONNX voice model from HuggingFace, and configures the TTS pipeline.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Ports & Services

| Service | Port | Host |
|---------|------|------|
| `raphael-mapper` | 8003 | `orin-nano` |
| TTS Server | varies | `thinkpad-p53` |

### Guardrails Summary

The registry enforces guardrails at multiple levels:

- **Routing guardrails** — Tier classification prevents lightweight models from receiving complex architectural prompts and prevents heavyweight models from wasting cycles on greetings.
- **Tool guardrails** — Replay gating (`replay_gate.py`) prevents duplicate executions; state locking (`state_lock.py`) prevents concurrent conflicting operations; contract operations (`contract_ops.py`) enforce pre/post conditions on tool invocations.
- **Latency guardrails** — The 2.5-second timeout on the LLM fallback and the `max_tokens: 6` cap ensure triage never becomes a bottleneck.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RCA** | Root Cause Analysis — a method for identifying the fundamental cause of a fault or problem. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies external knowledge to an LLM at inference time. |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages. |
| **system

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:59 AM EST.*
