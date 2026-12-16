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

`router_triage.py` evaluates prompts through a strict cascade—first match wins:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters are unconditionally routed to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
6. **Local model fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the OpenAI-compatible `/chat/completions` endpoint at `ROUTER_URL`. The model returns a single word: CHAT, CODE, or STRATEGY. Timeout is 2.5 seconds.
7. **Final fallback** — If the model call fails or returns an unparseable response, the strategy triggers are re-checked; otherwise the default is CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained capability the AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manipulate files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch management |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay attack gating and validation |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture-level planning operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Service heartbeat and liveness checks |

### Key Configuration Values

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one tier word.
- **`max_tokens: 6`** — Keeps the fallback model response minimal and fast.
- **`temperature: 0.0`** — Ensures deterministic classification.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Inference endpoint | Local node | (per `ROUTER_URL`) |

### Ansible Playbooks

Three primary playbooks govern deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the `en_US-amy-medium` ONNX voice model from HuggingFace, and configures the pipeline under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, handling the core orchestration layer.

### Systemd Integration

All deployed services run as systemd units under the `raphael` system user (shell: `/usr/sbin/nologin`, no home directory). The mapper service at `/opt/raphael-mapper` and the TTS service at `/opt/raphael-tts` each have dedicated units ensuring restart-on-failure and boot-time activation.

### Guardrails Summary

The registry enforces guardrails at two levels: **routing guardrails** (the triage cascade prevents misrouted prompts from consuming expensive model resources) and **execution guardrails** (tool modules like `state_lock.py`, `replay_gate.py`, and `contract_ops.py` prevent unauthorized or conflicting operations during task execution).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated Python environment preventing dependency conflicts between projects. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring services. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML play

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:27 PM EST.*
