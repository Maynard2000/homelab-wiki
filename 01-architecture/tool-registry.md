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

### Decision Flow

The `classify_tier()` function follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger scan** — Keywords like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

- **`file_ops.py`** — Read, write, and manage files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and branch management.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay attack gating and idempotency enforcement.
- **`state_lock.py`** — Distributed state locking to prevent conflicting operations.
- **`architect_ops.py`** — High-level architecture planning and multi-file surgery.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Service health heartbeat monitoring.

### Known Host Targets

The triage classifier recognises these hostnames as indicators that a prompt is operational (CODE or STRATEGY tier):

`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`

File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also signal a non-CHAT intent.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via the `deploy_mapper.yml` Ansible playbook to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a dedicated system user, sets up a Python virtual environment under the install directory, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System user | `maynard` (default) |

System dependencies installed via `apt`: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. The ONNX voice model and its JSON config are fetched from Hugging Face (base64-encoded URLs in the playbook vars).

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the core AI master service, copying the unit file to the appropriate systemd path and enabling the service.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Inference (router) | local | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **DNS** | Domain Name System — the internet's directory for resolving domain names to IP addresses. |
| **GPU** | Graphics Processing Unit — a specialised processor used for AI inference and parallel computation. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used throughout the API payloads. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and classify language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, used here for the Piper TTS voice model. |
| **RCA** | Root Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation —

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:12 AM EST.*
