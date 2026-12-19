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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters auto-escalate to STRATEGY.
3. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-message CHAT gate** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword scan** — Terms like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — The remaining ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The JSON payload sent to the model includes:

- **System prompt** — Instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.
- **User prompt** — Truncated to the first 500 characters to bound token usage.
- **Parameters** — `max_tokens: 6`, `temperature: 0.0` for deterministic, single-word output.

The known-targets list used in the short-message gate includes hostnames (`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`) and file extensions (`.py`, `.yml`, `.md`, `.json`, `.js`, `.html`). This prevents short but meaningful prompts like "check pihole" from being misrouted to CHAT.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module exposing functions that AI agents call post-routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Git clone, pull, commit, and branch operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating and validation |
| `state_lock.py` | State locking to prevent concurrent mutations |
| `architect_ops.py` | Architecture planning and diagramming |
| `contract_ops.py` | Contract and interface validation |
| `heartbeat_ops.py` | Service heartbeat and health monitoring |

## Deployment & Wiring

### Ansible Playbooks

The Raphael ecosystem deploys across multiple hosts using dedicated Ansible playbooks:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | ai-master | ai-master | — |

**Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) deploys to `orin-nano` (`orin-nano`). It creates a system user `raphael` with `/usr/sbin/nologin`, sets up the install directory at `/opt/raphael-mapper`, creates a Python virtual environment, and installs mapper dependencies. The service runs on port **8003**.

**Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (`thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `python3-pip`. The TTS pipeline uses the **Piper** voice engine with the `en_US-amy-medium` voice model, downloaded from Hugging Face as ONNX format. The install directory is `/opt/raphael-tts` with Piper at `/opt/piper`.

**AI Master** (`deploy_ai_master.yml`) deploys the core AI orchestration service and includes a systemd unit file for process management.

### Systemd Integration

Services are managed via systemd units deployed by the Ansible playbooks. The `deploy_ai_master.yml` playbook copies the systemd unit file to the appropriate path. The `deploy_mapper.yml` playbook follows the same pattern, ensuring the `raphael-mapper` service runs under the dedicated `raphael` system user with appropriate permissions (`0755` on the install directory).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation and AI inference |
| **LLM** | Large Language Model — an AI model trained on text data for generation and classification |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:13 PM EST.*
