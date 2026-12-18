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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — A truncated (500-char) prompt is sent to `qwen2.5-3b-instruct` via the local `/chat/completions` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the strategy keyword list is re-checked; anything remaining defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The payload is capped at 500 characters of user input and 6 output tokens to minimize latency.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Function |
|--------|----------|
| `file_ops.py` | Read, write, list files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace capture and replay |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Guard against replaying stale actions |
| `state_lock.py` | Prevent concurrent conflicting operations |
| `architect_ops.py` | High-level architecture planning |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node health and liveness checks |

### Guardrails

- **Replay gating** (`replay_gate.py`) ensures no action is executed twice.
- **State locking** (`state_lock.py`) prevents race conditions when multiple agents target the same host.
- **Contract validation** (`contract_ops.py`) verifies that a proposed change conforms to expected service interfaces before execution.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Router Inference | Local node | (via `ROUTER_URL`) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the `en_US-amy-medium` ONNX voice model from Hugging Face, and configures the pipeline under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

All playbooks use `become: true` for privilege escalation and follow a consistent pattern: create system user → create install directory → provision venv → install dependencies → deploy systemd unit.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under its respective service user (e.g., `raphael` for the mapper). Units are configured with `Restart=on-failure` semantics and are managed via standard `systemctl` commands.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis to identify the fundamental cause of a fault. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **LLM** | Large Language Model — a neural network trained on text to generate and understand language. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **DNS** | Domain Name System — the internet's directory translating domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated directory for Python packages, avoiding system-wide conflicts. |
| **systemd** | The default init system and service manager on most Linux distributions. |
| **Guardrails** | Safety mechanisms that prevent AI agents from executing harmful, duplicate, or out-of-scope actions. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:52 AM EST.*
