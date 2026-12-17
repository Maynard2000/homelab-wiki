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

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words that contain no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing parseable, the system re-checks strategy triggers and defaults to CODE.

The system prompt (`TRIAGE_SYSTEM`) instructs the classifier to reply with exactly one word. The prompt is truncated to 500 characters before sending to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **No external dependencies** in triage—only `json` and `urllib.request` from the standard library.
- **Timeout cap** of 2.5 seconds on the LLM fallback call prevents blocking.
- **Deterministic output** enforced via `temperature: 0.0` and `max_tokens: 6`.
- **Graceful degradation**: if the local model is unreachable, the keyword-based fallback still produces a valid tier.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Router Inference | Local endpoint (`ROUTER_URL`) | (varies) |

### Ansible Playbooks

Three key playbooks manage deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the AST repo and web contract mapper as a systemd service (`raphael-mapper`) on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and Python dependencies. Sets up `/opt/raphael-tts` and `/opt/piper` with the `en_US-amy-medium` voice model (ONNX format from Hugging Face).
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Services run under dedicated system users with `/usr/sbin/nologin` shells. The mapper service (`raphael-mapper`) is managed as a systemd unit installed via Ansible's `ansible.builtin.copy` module. Each service runs under its own user context for isolation.

### Wiring Summary

The router triage module reads `ROUTER_URL` from `config.py` and posts OpenAI-compatible chat completion requests to the local inference server. The Kanban tool modules are imported directly by the agent runtime—no network wiring needed. The Ansible playbooks handle the infrastructure layer: user creation, directory setup, venv provisioning, dependency installation, and systemd unit registration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, enabling cross-platform inference. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering chat, code, and strategy responses. |
| **Kanban** | A visual task management system; here it refers to the agent task runner that executes tools in sequence. |
| **RCA** | Root-Cause Analysis — systematic diagnosis of why a problem occurred. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible** | An automation tool that provisions and configures servers

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:47 PM EST.*
