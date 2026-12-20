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

### Routing Decision Flow

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known target identifiers (hostnames, file extensions), it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unrecognised response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the classifier to reply with exactly one word. The user prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files |
| `git_ops.py` | Git operations (clone, commit, push) |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain verification checks |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Health/heartbeat monitoring |

### Guardrails

- **Deterministic classification** — `temperature: 0.0` ensures the same prompt always routes the same way.
- **Timeout enforcement** — The 2.5-second timeout on the LLM fallback prevents blocking the pipeline.
- **Graceful degradation** — If the inference endpoint is unreachable, the function falls through to keyword-based defaults rather than failing.
- **Prompt truncation** — User input is capped at 500 characters for the LLM call; the full prompt length (≥601 chars) is itself a STRATEGY trigger.

## Deployment & Wiring

### Ansible Playbooks

The homelab uses Ansible playbooks to deploy Raphael-related services across nodes:

| Playbook | Target Host | Service / Port |
|----------|-------------|----------------|
| `deploy_mapper.yml` | `orin-nano` | `raphael-mapper` on port `8003` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | Raphael TTS server |
| `deploy_ai_master.yml` | Various | AI master service + systemd unit |

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` (`orin-nano`), the mapper service runs as user `raphael` under `/opt/raphael-mapper`. The playbook creates a system user with `/usr/sbin/nologin`, sets up a Python virtual environment, and installs dependencies. The service listens on port **8003**.

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`). Key details:

- **Install directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (ONNX format, downloaded from Hugging Face)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### Systemd Integration

The `deploy_ai_master.yml` playbook copies a systemd unit file to ensure the AI master service starts on boot and restarts on failure. The Raphael TTS and mapper services follow the same pattern—Ansible-managed systemd units with dedicated service users.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for analysis and mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a machine learning model trained on large text corpora to generate and understand language. |
| **Kanban** | A workflow management method using visual boards to track work items through stages (e.g., to-do, in-progress, done). |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:31 PM EST.*
