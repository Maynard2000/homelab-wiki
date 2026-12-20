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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ reasoning model |

### Routing Decision Flow

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. No external API keys or cloud dependencies are involved.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture diagram ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Guardrails

- **Prompt truncation** — User prompts are capped at 500 characters before LLM submission.
- **Timeout** — The `urllib` request uses a 2.5-second timeout to prevent blocking.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the fallback model returns a single classification word with no hallucination.
- **State locking** — `state_lock.py` prevents concurrent tool invocations from corrupting shared state.
- **Replay gating** — `replay_gate.py` blocks duplicate or replayed requests from re-executing destructive operations.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Router Inference | Local node | (via `ROUTER_URL`) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python venv.
- Installs mapper dependencies and configures a systemd unit (`raphael-mapper`) on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`):

- Installs system packages: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from Hugging Face.
- Configures a systemd service for the TTS pipeline.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation and configuration.

### Systemd Integration

All Raphael services run as dedicated systemd units under the `raphael` system user. Each unit is defined in its respective playbook and follows the pattern: create user → create directory → create venv → install dependencies → copy service code → install systemd unit → enable and start.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of a fault. |
| **LLM** | Large Language Model — AI model capable of understanding and generating text. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RAG** | Retrieval-Augmented Generation — technique combining document retrieval with LLM generation. |
| **Kanban** | A visual task management methodology; here refers to the task execution framework. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start/stop. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:28 PM EST.*
