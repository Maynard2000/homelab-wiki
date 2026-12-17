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

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unrecognised response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, max 6 tokens, temperature 0.0, and the prompt is truncated to the first 500 characters. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File CRUD, listing, permissions |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace inspection |
| `dom_verify.py` | Domain/DNS verification |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture diagram ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Known Host Targets

The triage classifier recognises these hostnames as CODE-tier signals when they appear in a prompt: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via the `deploy_mapper.yml` Ansible playbook to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |
| Runtime | Python venv under install dir |

The playbook creates the system user, sets up the install directory with `0755` permissions, provisions a Python virtual environment, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable target worker (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System deps | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system dependencies via `apt`, sets up the Piper TTS engine, and downloads the ONNX voice model and its JSON config from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the core AI master service, copying the unit file to the appropriate systemd path and enabling the service.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | (managed by Piper) |
| Inference (triage) | local | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models so they can run across different frameworks and hardware. |
| **RCA** | Root-Cause Analysis — the process of identifying the fundamental reason a fault or failure occurred. |
| **CRUD** | Create, Read, Update, Delete — the four basic operations on persistent data. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to understand and generate language.

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:17 PM EST.*
