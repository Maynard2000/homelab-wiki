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

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool/ops keyword scan** — Words like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model returns a single tier word.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Config Key | Source | Purpose |
|-----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, temperature `0.0`, max tokens `6`. The prompt is truncated to 500 characters before submission.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. The `trace_ops.py` module (recently updated) handles trace-level operations within the kanban pipeline.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The AST Mapper runs under a dedicated system user `raphael` with a Python venv at `/opt/raphael-mapper/venv`. The TTS server uses the Piper voice engine with the `en_US-amy-medium` ONNX model, installed alongside `ffmpeg`, `yt-dlp`, and `espeak-ng`.

## Deployment & Wiring

### Ansible Playbooks

Three playbooks govern Raphael service deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates the `raphael` system user (`/usr/sbin/nologin`, no home), sets up `/opt/raphael-mapper` with a venv, and deploys the AST/web contract mapper on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker` variable). Installs system dependencies via `apt`, sets up `/opt/raphael-tts` and `/opt/piper`, downloads the Amy medium voice model from HuggingFace.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Port Assignments

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Inference | (via `ROUTER_URL`) | HTTP |

### Systemd Integration

The AI master playbook copies a systemd unit file to the target host. The mapper service runs as the `raphael` system user with `become: true` privilege escalation during deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — an AI model trained on large text corpora to understand and generate human-like text. |
| **Kanban** | A visual task management method using boards and cards to track work items through stages. |
| **Venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages background services and their lifecycle. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines over SSH. |
| **Tier** | A classification level in the routing model (CHAT, CODE, STRATEGY) that determines which AI model handles a request. |
| **Guardrails** | Safety constraints and routing rules that prevent misrouted requests from reaching the wrong model or executing unintended actions. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:04 PM EST.*
