# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible, multi-file surgery | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known infrastructure targets (hostnames, file extensions), it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log", "restart" route to CODE.
5. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the model call fails or returns an unrecognised response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key design constraints:
- **No external dependencies** — Uses only `json` and `urllib.request` from the standard library.
- **Prompt truncation** — User prompts are capped at 500 characters before being sent to the fallback model.
- **Timeout guard** — 2.5-second timeout prevents triage from blocking the pipeline.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, edit files on target hosts |
| `git_ops.py` | Clone, commit, push, branch management |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating and validation |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract and interface validation |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | — |
| AI Master | (per playbook) | — |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated `raphael` system user (nologin shell, no home directory). It installs to `/opt/raphael-mapper` with its own Python virtual environment.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to the Ubuntu compute node (`thinkpad-p53` by default). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`, then sets up the Piper TTS engine at `/opt/piper` with the `en_US-amy-medium` voice model.

## Deployment & Wiring

### Ansible Playbooks

All deployments are driven from the `homelab-iac` repository:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user, sets up `/opt/raphael-mapper`, creates a Python venv, and installs mapper dependencies. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker` variable). Installs apt dependencies, downloads the Piper voice model via base64-encoded HuggingFace URLs, and configures the TTS pipeline at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Services run as systemd units managed by Ansible. The mapper service uses `become: true` with the dedicated `raphael` user, ensuring privilege separation. The TTS pipeline runs under the `maynard` user (or `ansible_user` if defined).

### Guardrails Summary

The registry enforces guardrails at multiple layers:
- **Routing guardrails** — Tier classification prevents low-complexity prompts from consuming expensive model resources.
- **Tool guardrails** — `replay_gate.py` and `state_lock.py` prevent duplicate or conflicting operations.
- **Contract guardrails** — `contract_ops.py` and `dom_verify.py` validate that operations conform to expected interfaces and domain rules before execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **DNS** | Domain Name System — the internet

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:54 PM EST.*
