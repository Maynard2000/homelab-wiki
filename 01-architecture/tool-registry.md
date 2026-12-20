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

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — Messages ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies.
6. **Final fallback** — On LLM failure, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. No external libraries are used—only `json` and `urllib.request` from the Python standard library.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call post-routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git commit, push, diff, log |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Heartbeat and health signals |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Hostname (`IP`) | Role |
|------------------|------|
| `orin-nano` | AST Repo & Web Contract Mapper |
| `thinkpad-p53` | TTS Server & Pipeline |
| Various workers | AI Master systemd services |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` on **port 8003**. Key details:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Virtual environment:** Python 3 venv created at `/opt/raphael-mapper/venv`
- **Service name:** `raphael-mapper` (systemd unit)

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions the venv, and installs mapper dependencies.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable). Key details:

- **User:** `maynard` (or `ansible_user` override)
- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (ONNX format, downloaded from HuggingFace)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### AI Master Service (`deploy_ai_master.yml`)

Deploys the AI Master systemd unit across worker nodes. The playbook copies the systemd unit file to the appropriate path and enables the service.

### Port Summary

| Service | Port | Host |
|---------|------|------|
| Raphael Mapper | 8003 | `orin-nano` |
| Router Triage | Via `ROUTER_URL` | Local inference |

All deployments use `become: true` for privilege escalation and follow the pattern of system user → directory → venv → dependencies → systemd unit.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a machine learning model trained on vast text data to understand and generate human-like language. |
| **systemd** | The init system and service manager used by most modern Linux distributions to start, stop, and manage background services. |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages, preventing dependency conflicts. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:00 AM EST.*
