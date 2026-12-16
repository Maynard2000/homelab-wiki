# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, multi-file, Ansible | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server. The LLM fallback payload is hardcoded:

- **Model**: `qwen2.5-3b-instruct`
- **Max tokens**: 6 (only enough for one tier word)
- **Temperature**: 0.0 (deterministic)
- **Timeout**: 2.5 seconds
- **Prompt truncation**: First 500 characters only

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, create, delete files |
| `git_ops.py` | Clone, commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation and enforcement |

### Guardrails

- **Single-tier enforcement**: Every prompt resolves to exactly one tier—no multi-tier fan-out at the router level.
- **Deterministic fallback**: Temperature 0.0 and max_tokens 6 ensure the LLM fallback cannot hallucinate or over-generate.
- **State locking**: `state_lock.py` prevents concurrent tool invocations from conflicting.
- **Replay gating**: `replay_gate.py` ensures idempotent execution of tool calls.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Raphael TTS | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as a systemd service named `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under its own system user (e.g., `raphael` with `/usr/sbin/nologin` shell). The mapper service is installed at `/opt/raphael-mapper` with mode `0755`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method for identifying the underlying cause of a fault or failure. |
| **LLM** | Large Language Model — a machine learning model trained on text data to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines retrieval of relevant documents with LLM generation for more accurate answers. |
| **Idempotent** | An operation that produces the same result whether executed once or multiple times—safe to replay. |
| **Venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages. |
| **Piper** | A fast, local neural text-to-speech system designed for embedded and edge devices. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models for cross-platform inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:43 PM EST.*
