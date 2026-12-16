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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, strategy triggers are re-checked; otherwise the prompt defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction that constrains the fallback model to a single-word output. Key design choices:

- **No external dependencies** — Uses only `json` and `urllib.request` from the standard library.
- **Timeout guard** — The HTTP request to the inference endpoint has a 2.5-second timeout, preventing blocking on slow or unavailable models.
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible classification from the fallback model.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. The tool suite covers:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Known Hostname Targets

The router recognizes these hostnames as CODE-tier signals when they appear in prompts: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also trigger CODE routing.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via the `deploy_mapper.yml` Ansible playbook to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The voice model ONNX file and its JSON config are fetched from Hugging Face (URLs provided as base64-encoded strings in the playbook vars).

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the AI master service, copying the unit file to the appropriate systemd path.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Router Triage (inference) | Local endpoint | Configured via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy with domain-specific knowledge. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and transformation. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on vast text data to understand and generate human-like language. |
| **JSON** | JavaScript Object Notation — a lightweight text format for

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:24 AM EST.*
