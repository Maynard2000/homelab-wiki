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

`router_triage.py` evaluates prompts through a strict cascade—first match wins:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions (e.g., `ai-master`, `z170n`, `.py`, `.yml`), it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — For anything still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; otherwise the default is CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay gating to prevent duplicate actions |
| `state_lock.py` | State locking for concurrent task safety |
| `architect_ops.py` | Architecture-level planning operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Health-check and heartbeat monitoring |

### Key Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction that constrains the fallback model to output exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Repo & Web Contract Mapper | `orin-nano` | 8003 |
| Raphael TTS Server & Pipeline | `thinkpad-p53` (default) | — |

### Ansible Playbooks

Three primary playbooks handle deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the mapper package. Runs as a systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a configurable worker node (defaults to `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under systemd. The mapper service (`raphael-mapper`) runs as the `raphael` system user with a nologin shell. The TTS pipeline runs under the deploy user (defaults to `maynard`). Both use virtual environments to isolate Python dependencies from the system interpreter.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **RCA** | Root Cause Analysis — a method of problem decomposition to identify the fundamental reason for a fault or failure. |
| **DNS** | Domain Name System — the internet's directory service that translates domain names into IP addresses. |
| **LLM** | Large Language Model — an AI model trained on large text corpora to generate and understand language. |
| **Venv** | Virtual Environment — an isolated Python environment that keeps project dependencies separate from the system Python. |
| **Kanban** | A visual task management methodology using boards and cards to track work items through stages. |
| **Triage** | The process of quickly assessing and prioritizing incoming requests—in this case, classifying prompts into routing tiers. |
| **Systemd** | The init system and service manager used by most modern Linux distributions to manage background services. |
| **Ansible** | An open-source automation tool for configuring, provisioning, and deploying software across multiple machines using YAML playbooks. |
| **Piper** | A fast, local neural TTS system optimized for edge and embedded hardware. |
| **Guardrails** | Constraints and validation rules that prevent AI agents from taking unauthorized or unsafe actions. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:24 PM EST.*
