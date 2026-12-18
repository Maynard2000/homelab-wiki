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

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — A JSON payload is sent to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the [LLM](/glossary#llm) call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

| Config Key | Purpose |
|------------|---------|
| `ROUTER_URL` | Base URL of the local inference endpoint (e.g., Ollama-compatible API) |

The `TRIAGE_SYSTEM` prompt is a hard-coded system message that instructs the 3B model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The user prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create/delete |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating and idempotency |
| `state_lock.py` | State locking for concurrent safety |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation and enforcement |
| `heartbeat_ops.py` | Heartbeat monitoring and reporting |

These tools are invoked by the kanban runner after a prompt has been classified and dispatched to the appropriate model tier. The runner orchestrates tool calls based on the agent's plan.

## Deployment & Wiring

### Ansible Playbooks

The homelab uses Ansible playbooks to deploy Raphael-related services across nodes:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Service port:** `8003`
- Creates a Python virtual environment, installs dependencies, and configures a systemd unit.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on an Ubuntu compute node (defaults to `thinkpad-p53`):

- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded via base64-encoded HuggingFace URLs)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- Uses `piper` for ONNX-based text-to-speech inference.

### deploy_ai_master.yml

Deploys the AI master service with a systemd unit file copied to the target node's systemd directory.

### Systemd Integration

All deployed services run as systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd path. Each service runs under a dedicated system user with minimal privileges.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook that translates domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **RCA** | Root Cause Analysis — a systematic process for identifying the fundamental cause of a fault or problem. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM generation with external knowledge retrieval to improve accuracy. |
| **TTS** | Text-to-Speech — the technology of converting written text into spoken audio output. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:23 PM EST.*
