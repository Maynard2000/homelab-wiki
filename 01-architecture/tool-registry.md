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

### Router Triage Decision Layers

The `classify_tier()` function in `router_triage.py` applies a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤4 words with no known host or file-extension targets default to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing parseable, the function re-checks strategy triggers; otherwise it defaults to CODE.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace capture & replay |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation ops |
| `heartbeat_ops.py` | Heartbeat monitoring |

### Guardrails

- The triage system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with **only one word**: `CHAT`, `CODE`, or `STRATEGY`.
- Prompt text is truncated to 500 characters before LLM inference to bound latency.
- The `ROUTER_URL` is sourced from `config.py`, keeping endpoints environment-specific and out of code.
- Tool modules operate under the `ee-kanban-runner` service context, isolated from the router process.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Router inference endpoint | Local | via `ROUTER_URL` |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python venv.
- Runs as systemd service `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with voice model `en_US-amy-medium` (ONNX).
- Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.

**`deploy_ai_master.yml`** handles the AI master node deployment including systemd unit creation.

### Systemd Integration

Each deployed service registers a systemd unit managed by Ansible's `ansible.builtin.copy` module targeting the standard systemd unit path. Services run under dedicated non-root users (`raphael`, `maynard`) with `become: true` for privilege escalation during install.

### Wiring Summary

- The router triage module is imported directly by the dispatch layer—no network hop for classification logic itself, only for the optional LLM fallback call.
- Kanban tool modules are invoked by the agent runtime after routing completes.
- All deployment is idempotent via Ansible; re-running playbooks converges state without manual intervention.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into audible speech output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root-Cause Analysis — systematic identification of the underlying cause of a fault. |
| **LLM** | Large Language Model — a neural network trained on text to generate and classify language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation. |
| **RAM** | Random-Access Memory — volatile working memory in a computer. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick form factor. |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages. |
| **systemd** | The init system and service manager on modern Linux distributions. |
| **Ansible** | An automation tool for configuring and deploying software across servers. |
| **Kanban** | A visual workflow management method; here refers to the task-runner service. |
| **Idempotent** | An operation that produces the same result whether run once

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:35 PM EST.*
