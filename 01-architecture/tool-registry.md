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

### Triage Decision Layers (in order)

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log` route to CODE.
6. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the model call fails or returns no match, the system re-checks strategy triggers; otherwise it defaults to CODE.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/ownership verification |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning & scaffolding |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.
- **Prompt truncation** — User prompts are capped at 500 characters before being sent to the fallback model to control latency.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | varies |

### Ansible Playbooks

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper`.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and sets up the `en_US-amy-medium` voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

All Raphael services run as systemd units under a dedicated `raphael` system user (shell: `/usr/sbin/nologin`, no home directory). Playbooks use `become: true` for privilege escalation and `become_user` for service-level isolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — a method for identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **vLLM** | A high-performance library for serving large language models with efficient memory management. |
| **Ollama** | A local runtime for running open-weight language models on commodity hardware. |
| **Piper** | A fast, local neural TTS engine designed for edge deployment. |
| **Kanban** | A workflow management system using visual boards to track work items through stages. |
| **Guardrails** | Constraints or rules that prevent an AI system from taking unintended or unsafe actions. |
| **Dispatch** | The act of routing a request to the correct handler, model, or tool based on classification. |
| **Tier** | A routing category (CHAT, CODE, STRATEGY) that determines which model or toolchain handles a prompt. |
| **Systemd** | The init system and service manager on Linux; manages how background services start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML playbooks. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:12 PM EST.*
