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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, strategy triggers are re-checked; otherwise defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

Key design choices:
- **No external dependencies** — Uses only `json` and `urllib.request` from the standard library.
- **Truncation guard** — Prompts are capped at 500 characters for the LLM call to bound latency.
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call post-routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Known Host Targets

The triage recognizes these hostnames as CODE-tier indicators: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also trigger CODE routing.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as systemd service `raphael-mapper` on port 8003.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to the Ubuntu compute node (defaults to `thinkpad-p53`):
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with voice model `en_US-amy-medium` (ONNX format).
- Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.

**`deploy_ai_master.yml`** handles systemd unit deployment for the AI master service.

### Guardrails Summary

- **No prompt exceeds the triage layer** — every request passes through `classify_tier()` before reaching any model.
- **Tool modules are post-routing only** — agents cannot invoke tools before tier assignment.
- **State locking** (`state_lock.py`) prevents concurrent conflicting operations.
- **Replay gating** (`replay_gate.py`) blocks duplicate or replayed requests.
- **Contract operations** (`contract_ops.py`) validate that agent outputs conform to expected schemas before execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **ONNX** | Open Neural Network Exchange — open format for representing machine learning models |
| **RAG** | Retrieval-Augmented Generation — technique combining search with generation |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **URL** | Uniform Resource Locator — address of a resource on the web |
| **API** | Application Programming Interface — set of

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:53 AM EST.*
