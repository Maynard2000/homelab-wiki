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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, *systemd* force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤4 words with no known host/file target default to CHAT.
4. **Tool keyword triggers** — Words like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *log*, *restart* route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, strategy triggers are re-checked; otherwise the prompt defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before sending to the model.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/list operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning actions |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

These modules are invoked by the AI agent after routing has determined the tier and selected the appropriate model. The registry acts as the guardrail layer—no tool executes outside the tier's permission scope.

## Deployment & Wiring

### Deploy Playbooks

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks from `homelab-iac/`:

| Playbook | Target Host | Service | Port |
|----------|------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **User:** `raphael` (system user, `/usr/sbin/nologin`)
- **Install dir:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install directory → provisions Python venv → installs mapper dependencies → deploys systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (default, overridable via `target_worker`)
- **User:** `maynard` (or `ansible_user`)
- **Install dirs:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS)
- **System deps:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice assets:** Downloaded from HuggingFace (base64-encoded URLs for ONNX model and JSON config).

### AI Master (`deploy_ai_master.yml`)

Deploys the core AI orchestration service with a systemd unit file. The playbook copies the unit file to the appropriate systemd path and enables the service.

### Network & Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Inference (router fallback) | local endpoint | via `ROUTER_URL` |

All services run under dedicated system users with minimal privileges. The triage module itself has no systemd unit—it is imported as a library by the dispatch layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **TTS** | Text-to-Speech — converting text into spoken audio |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **LLM** | Large Language Model — AI model capable of text generation |
| **ONNX** | Open Neural Network Exchange — open format for ML models |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **venv** | Python Virtual Environment — isolated Python package space |
| **systemd** | Linux init system and service manager |
| **Ansible** | Automation tool for provisioning and configuration management |
| **Tier** | A

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:15 PM EST.*
