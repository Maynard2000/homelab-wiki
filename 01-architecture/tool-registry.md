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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible, multi-file | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function evaluates prompts through a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts of ≤ 4 words with no known target hostnames or file extensions default to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the strategy triggers are re-checked; if matched, STRATEGY wins, otherwise CODE is the default.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback call uses a system prompt (`TRIAGE_SYSTEM`) that instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY. The request is capped at 6 tokens to minimize latency.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace/replay operations |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture operations |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat/health checks |

### Known Target Hostnames

The router recognizes these hostnames as signals for CODE-tier routing: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also trigger CODE classification.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system user, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable worker node (defaults to `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The voice model and its JSON config are fetched from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the core AI master process, ensuring the router triage endpoint is available at boot.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Inference endpoint | Local (ROUTER_URL) | Configured in `config.py` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RCA** | Root-Cause Analysis — systematic investigation to identify the fundamental reason for a fault or failure. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language (e.g., qwen2.5-3b-instruct). |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used for API requests and responses. |
| **URL** | Uniform Resource Locator — the address of a resource on a network (e.g., the inference endpoint). |
| **API** | Application Programming Interface — a set of definitions and protocols for building and integrating software. |
| **systemd** | The init system and service manager on Linux; manages daemons, startup order, and

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:26 PM EST.*
