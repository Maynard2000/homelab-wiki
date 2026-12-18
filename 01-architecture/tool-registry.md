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

The `classify_tier()` function in `router_triage.py` applies a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions (e.g., `ai-master`, `z170n`, `.py`, `.yml`), it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `rag`, `wiki` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, strategy triggers are re-checked; otherwise the default is CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log retrieval |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating for idempotent task execution |
| `state_lock.py` | State locking to prevent concurrent mutations |
| `architect_ops.py` | High-level architecture planning actions |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Health check and heartbeat monitoring |

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` (default) | — |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as service `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded Hugging Face URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

All playbooks use `become: true` for privilege escalation and follow a consistent pattern: create system user → create install directory → provision venv → install dependencies → deploy systemd unit.

### Systemd Integration

Services are managed via systemd units deployed by the Ansible playbooks. The `deploy_ai_master.yml` playbook copies the unit file to the target host's systemd directory. Each service runs under a dedicated non-login system user for security isolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault or failure |
| **DNS** | Domain Name System — the internet's directory that maps domain names to IP addresses |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language |
| **Venv** | Python Virtual Environment — an isolated directory containing a Python installation and dependencies, preventing conflicts between projects |
| **Idempotent** | A property of operations that can be applied multiple times without changing the result beyond the initial application |
| **Systemd** | The init system and service manager used by most modern Linux distributions to start, stop, and manage background services |
| **Kanban** | A workflow management method using visual boards to track work items through stages of completion |
| **Triage** | The process of quickly assessing and categorizing incoming requests to determine priority and routing |
| **Piper** | A fast, local neural TTS system designed for embedded and edge devices |
| **Ansible** | An open-source automation tool for configuring, provisioning, and deploying software across servers using YAML playbooks |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:34 AM EST.*
