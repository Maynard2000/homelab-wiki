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

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤ 4 words with no known target hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Terms like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log" route to CODE.
5. **LLM fallback** — If all heuristics miss, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On timeout or exception, the strategy triggers are re-checked; if none match, the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. Key parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Model | `qwen2.5-3b-instruct` | Lightweight classifier |
| `max_tokens` | 6 | Single-word response only |
| `temperature` | 0.0 | Deterministic output |
| Timeout | 2.5s | Edge-hardware latency budget |
| Prompt truncation | 500 chars | Keeps payload small |

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

- **`file_ops.py`** — Read, write, list, and delete files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay gating to prevent duplicate or stale task execution.
- **`state_lock.py`** — State locking to prevent concurrent conflicting operations.
- **`architect_ops.py`** — High-level architecture planning and multi-file surgery.
- **`contract_ops.py`** — Contract validation between services and components.

### Known Target Hostnames

The router recognizes these hostnames as signals for CODE-tier routing: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also trigger CODE classification.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a dedicated system user, sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable target worker (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| Dependencies | ffmpeg, yt-dlp, espeak-ng |

The playbook installs system packages via apt, downloads the ONNX voice model and its JSON config from Hugging Face, and sets up the Piper TTS pipeline.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the AI master node, ensuring the router triage endpoint is available at boot.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Router Triage | ai-master | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TTS** — Text-to-Speech. Converting written text into spoken audio output.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code.
- **RCA** — Root Cause Analysis. A method of problem diagnosis to identify the fundamental cause of a fault.
- **DNS** — Domain Name System. The internet's phonebook that maps domain names to IP addresses.
- **ONNX** — Open Neural Network Exchange. An open format for representing machine learning models.
- **LLM** — Large Language Model. A machine learning model trained on text data to generate and understand language.
- **JSON** — JavaScript Object Notation. A lightweight data-interchange format used throughout the API calls.
- **Kanban** — A workflow management method using visual boards to track task state and progression.
-

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:25 AM EST.*
