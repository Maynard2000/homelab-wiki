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

`router_triage.py` evaluates prompts through a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames, file extensions), it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The system prompt instructs the model to reply with exactly one word.
6. **Final fallback** — If the model call fails or returns an unrecognised word, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff repositories |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace capture and replay |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Guard against replaying stale actions |
| `state_lock.py` | Prevent concurrent conflicting operations |
| `architect_ops.py` | High-level architecture planning |
| `contract_ops.py` | Enforce inter-service contracts |
| `heartbeat_ops.py` | Liveness and health signal management |

### Guardrails

- **State locking** (`state_lock.py`) prevents two agents from mutating the same resource simultaneously.
- **Replay gating** (`replay_gate.py`) blocks execution of actions that have already been completed, avoiding duplicate deploys or conflicting git pushes.
- **Contract enforcement** (`contract_ops.py`) validates that inter-service API calls match expected schemas before dispatch.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper Python dependencies and configures a systemd unit (`raphael-mapper`).
- Service listens on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the Raphael TTS Server & Pipeline to a compute node (default: `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from HuggingFace.
- Runs under user `maynard` (or `ansible_user` override).

**`deploy_ai_master.yml`** handles systemd unit creation for the AI master service, copying the unit file to the appropriate systemd path.

### Router Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint serving `qwen2.5-3b-instruct`. The triage module communicates via standard OpenAI-compatible `/chat/completions` API, keeping the integration portable across any local LLM server that exposes that interface.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **API** | Application Programming Interface — a defined way for software components to communicate. |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data exchange. |
| **systemd** | The init system and service manager on Linux, responsible for starting and managing daemons. |
| **Ansible** | An automation tool for provisioning and configuring servers using YAML playbooks. |
| **Kanban** | A visual workflow management method; here it refers to the task execution pipeline. |
| **RCA** | Root Cause Analysis

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:23 AM EST.*
