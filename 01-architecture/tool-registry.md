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

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known target identifiers (hostnames, file extensions), it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction block that constrains the fallback model to output exactly one word. No external libraries are required—only `json` and `urllib.request` from the standard library.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Function |
|--------|----------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `state_lock.py` | Prevent concurrent mutations |
| `heartbeat_ops.py` | Service health monitoring |

### Guardrails

- **State locking** (`state_lock.py`) prevents race conditions when multiple agents attempt simultaneous file or git operations.
- **Replay gating** (`replay_gate.py`) ensures destructive operations are validated before execution.
- **Contract operations** (`contract_ops.py`) enforce interface agreements between agents and tools.
- **Domain verification** (`dom_verify.py`) validates that operations target the correct domain/host.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service with systemd unit configuration.

### Systemd Integration

All deployed services run under systemd. The mapper service (`raphael-mapper`) executes as the `raphael` system user with `/usr/sbin/nologin` shell. The TTS pipeline runs under the `maynard` user (default `ansible_user`). Each playbook ensures idempotent deployment—directories are created only if missing, venvs are provisioned with `creates:` guards, and services are registered as systemd units for automatic restart on failure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **LLM** | Large Language Model — the AI model class powering inference and classification. |
| **Venv** | Python Virtual Environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring services. |
| **Kanban** | A workflow management method; here refers to the task runner that executes tool modules. |
| **Idempotent** | A deployment that produces the same result whether run once or multiple times. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing. |
| **Guardrails** | Safety constraints that prevent agents from executing unauthorized or conflicting operations. |
| **Onnx** | Open Neural Network Exchange — an open format for machine learning models, used here for TTS voice models. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:57 AM EST.*
