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

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, prompt truncated to 500 characters, `max_tokens: 6`, `temperature: 0.0` for deterministic classification.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call post-routing:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/list operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning tasks |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Known Hostnames & File Extensions

The triage classifier maintains a `known_targets` tuple for short-prompt disambiguation: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, plus file extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates the system user, install directory, Python venv, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System deps | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system dependencies via apt, sets up the Piper TTS engine, and downloads the ONNX voice model from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the AI master process, ensuring the router triage and tool dispatch layer runs as a persistent service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with fetched context from external sources |
| **AST** | Abstract Syntax Tree — structured representation of source code used for analysis |
| **TTS** | Text-to-Speech — converting text input into spoken audio output |
| **ONNX** | Open Neural Network Exchange — open format for representing machine learning models |
| **LLM** | Large Language Model — AI model trained on massive text corpora for generation tasks |
| **Kanban** | Visual workflow management method; here refers to the task-runner architecture |
| **RCA** | Root-Cause Analysis — systematic process for identifying the origin of faults |
| **DNS** | Domain Name System — internet's phonebook mapping domain names to IP addresses |
| **Idempotency** | Property ensuring repeated operations produce the same result without side effects |
| **Systemd** | Linux init system and service manager responsible for starting/monitoring daemons |
| **Ansible** | Automation tool for configuration management and application deployment |
| **Venv** | Python virtual environment — isolated directory for Python packages |
| **Tier** | Classification level (CHAT/CODE/STRATEGY) determining which model handles a request |
| **Guardrails** | Constraints and validation rules preventing unsafe or misrouted actions |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:51 AM EST.*
