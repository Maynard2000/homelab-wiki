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
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function evaluates prompts in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤ 4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "restart" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model returns a single tier word.
6. **Final fallback** — If the LLM call fails, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The payload is capped at 500 characters of user input to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` serves a discrete operational domain:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/list files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture diagram & plan ops |
| `contract_ops.py` | API contract validation |

### Deployment Targets

The registry and its supporting services deploy across multiple homelab nodes:

| Host | Role | Service |
|------|------|---------|
| `orin-nano` | AST Repo & Web Contract Mapper | `raphael-mapper` (port 8003) |
| `thinkpad-p53` | TTS Server & Pipeline | `raphael-tts` |
| Various | AI Master systemd services | Per-node systemd units |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` as a systemd-managed service:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Port**: `8003`
- **Runtime**: Python venv created under the install directory
- **Ownership**: `raphael:raphael`, directory mode `0755`

The playbook creates the system user, install directory, and virtual environment, then installs Python dependencies and deploys the systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker` variable):

- **Install directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (ONNX format)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: Defaults to `maynard` (via `ansible_user`)

Voice model files are fetched from Hugging Face (base64-encoded URLs in the playbook for auditability).

### AI Master Deployment (`deploy_ai_master.yml`)

Handles systemd unit creation and service registration across worker nodes. The playbook copies unit files to the appropriate systemd path and enables services.

### Guardrails Summary

- **Triage timeout**: 2.5 seconds hard cap on LLM fallback calls.
- **Prompt truncation**: User input capped at 500 chars for the triage model.
- **Length override**: Prompts ≥ 601 characters auto-route to STRATEGY regardless of content.
- **Default fallback**: CODE tier is the safe default when all other heuristics fail.
- **No external dependencies**: Triage uses only `urllib` and `json` from the standard library.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **LLM** | Large Language Model — AI models trained on massive text corpora for generation tasks |
| **Kanban** | A workflow management method using visual boards to track work items through stages |
| **Systemd** | The init system and service manager used by most modern Linux distributions |
| **Venv** | Python virtual environment — an isolated directory for Python packages |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge base content |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses |
|

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:34 AM EST.*
