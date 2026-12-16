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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies.
6. **Final fallback** — On timeout or error, the strategy keyword list is re-checked; anything matching goes STRATEGY, everything else defaults to CODE.

## Configuration & Components

### Router Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt is hardcoded in `TRIAGE_SYSTEM` and instructs the fallback model to reply with exactly one word. The payload is constructed inline using `urllib.request`—no requests library, no session management.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution. Recent changes have been tracked in `contract_ops.py`, which handles contract-related operations in the kanban pipeline.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated `raphael` system user with `/usr/sbin/nologin` shell. It creates a Python venv at `/opt/raphael-mapper/venv` and listens on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to a configurable worker node (default: `thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. It uses the **Piper** TTS engine with the `en_US-amy-medium` voice model, downloading ONNX weights from Hugging Face. The install directory is `/opt/raphael-tts` with Piper at `/opt/piper`.

## Deployment & Wiring

### Ansible Playbooks

All Raphael services are deployed via Ansible playbooks stored in `homelab-iac/playbooks/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user, sets up `/opt/raphael-mapper`, provisions a Python venv, and configures the service on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets a configurable worker (`target_worker` var, default `thinkpad-p53`), installs apt dependencies, sets up the Piper TTS pipeline with the Amy medium voice model.
- **`deploy_ai_master.yml`** — Handles systemd unit deployment for the AI master service.

### Port Assignments

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | Configured via `ROUTER_URL` | HTTP |

### Systemd Integration

Services run under dedicated system users with no login shell. The `deploy_ai_master.yml` playbook copies systemd unit files to the target host. The mapper service runs as user `raphael` with `become: true` for privilege escalation during installation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis to identify the fundamental cause of a fault. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine optimized for edge and embedded hardware. |
| **Kanban** | A visual task management methodology; here it refers to the AI agent task execution pipeline. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies relevant documents to an LLM at inference time. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts between projects. |
| **systemd** | The init system and service manager used by most modern Linux distributions to manage daemons. |
| **triage** | The process of quickly classifying and prioritizing incoming requests before full processing. |
| **CHAT / CODE / STRATEGY** | The three routing tiers: conversational replies, single-file/tool operations, and multi-file architectural work respectively. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:53 PM EST.*
