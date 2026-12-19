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

## Configuration & Components

### Triage Decision Layers (in order)

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies. The response is parsed for the first matching tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; the default is CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a discrete capability:

| Module | Function |
|--------|----------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay safety gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture plan generation |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model. Instructs it to reply with exactly one word: CHAT, CODE, or STRATEGY.
- **`known_targets`** — A tuple of hostnames (`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`) and file extensions used to prevent short messages from being misrouted.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper dependencies and configures a systemd unit (`raphael-mapper`).
- Runs as the `raphael` user on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a compute node (default: `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` voice model (ONNX + JSON) from Hugging Face.
- Configures a systemd service for the TTS pipeline.

**`deploy_ai_master.yml`** handles the core AI master deployment including systemd unit creation for the router and dispatch services.

### Guardrails Summary

- **No external API calls** — Triage uses only `urllib` to a local endpoint.
- **Timeout enforcement** — 2.5-second hard timeout on LLM fallback prevents blocking.
- **Deterministic fallback** — Failed LLM calls default to CODE tier (safe middle ground).
- **State locking** — `state_lock.py` prevents concurrent tool execution conflicts.
- **Replay gating** — `replay_gate.py` ensures destructive operations require explicit confirmation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **TTS** | Text-to-Speech — converting text into audible speech |
| **LLM** | Large Language Model — AI model capable of text generation |
| **ONNX** | Open Neural Network Exchange — open format for ML models |
| **TTL** | Time To Live — how long a cached or routed item remains valid |
| **Kanban** | Visual workflow management system using cards and boards |
| **RCA** | Root Cause Analysis — systematic process for identifying fault origins |
| **systemd** | Linux init system and service manager |
| **Ansible** | Automation tool for provisioning and configuration management |
| **venv** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:45 AM EST.*
