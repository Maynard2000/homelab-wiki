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

### Router Triage Decision Flow

`router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns nothing parseable, the system re-checks strategy triggers; otherwise defaults to CODE.

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without touching triage logic.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained capability the AI agents can invoke:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Commit, diff, branch ops |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace/log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat/health checks |

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python venv.
- Runs as a systemd service named `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a configurable worker (default `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with voice model `en_US-amy-medium` (ONNX format).
- Installs to `/opt/raphael-tts` with Piper binaries in `/opt/piper`.
- Uses `ansible_user` (default `maynard`) as the service account.

**`deploy_ai_master.yml`** handles the AI master node deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Guardrails Summary

- **No external API calls** in triage—only local inference via `ROUTER_URL`.
- **Timeout hard cap** at 2.5 seconds on the fallback LLM call.
- **Deterministic fallback**—if the LLM fails, the system never drops the request; it defaults to CODE tier.
- **System users** are non-interactive (`nologin` shell, no home directory).
- **Service isolation**—each Raphael service runs under its own dedicated system user with scoped filesystem permissions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis. |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **LLM** | Large Language Model — AI models trained on massive text corpora for generation tasks. |
| **Kanban** | A visual workflow management method using cards and boards to track work items. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. |
| **Venv** | Python virtual environment — an isolated directory for Python packages. |
| **RAG** | Retrieval-Augmented Generation — combining search/retrieval with LLM generation. |
| **Tier** | A classification level determining which model or toolchain handles a request. |
| **Guardrail** | A constraint or safety rule preventing unintended system behavior. |
| **Piper** | A fast, local neural TTS system optimized for edge deployment. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:21 PM EST.*
