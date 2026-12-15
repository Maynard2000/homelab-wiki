# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `inventory`, `rag`, `wiki`, `log` route to CODE.
5. **Local model fallback** — A JSON payload is sent to the `ROUTER_URL` endpoint (configured in `config.py`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the model call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

These modules live under `ee-kanban-runner/app/tools/` and are invoked by AI agents after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrency |

### Configuration File

The `config.py` module exports `ROUTER_URL`, the base URL for the local inference endpoint. This is the only external configuration the triage module requires.

## Deployment & Wiring

### Playbooks & Services

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks:

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | raphael-mapper | 8003 |
| `thinkpad-p53` | raphael-tts | (default) |

**Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`): Deploys to `orin-nano` under `/opt/raphael-mapper`. Creates a system user `raphael` with `/usr/sbin/nologin` shell, sets up a Python venv, and installs mapper dependencies. Runs as a systemd service named `raphael-mapper` on port **8003**.

**Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`): Deploys to `thinkpad-p53` (configurable via `target_worker` variable). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `curl`. Sets up Piper TTS with the `en_US-amy-medium` voice model, downloading ONNX weights from HuggingFace. Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.

**AI Master** (`deploy_ai_master.yml`): Deploys the core AI orchestration layer with a systemd unit file.

### Port Summary

| Service | Port | Host |
|---------|------|------|
| Raphael Mapper | 8003 | orin-nano |
| Router Triage | (inference endpoint) | local |

### Systemd & Guardrails

All services run under dedicated system users with minimal privileges. The `state_lock.py` module prevents concurrent tool execution conflicts. The `replay_gate.py` module ensures idempotent operations. The triage module's 2.5-second timeout and `temperature: 0.0` setting provide deterministic, fast routing without blocking the request pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground AI responses |
| **DNS** | Domain Name System — the internet's phonebook mapping names to IPs |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models |
| **JSON** | JavaScript Object Notation — lightweight data interchange format |
| **venv** | Python Virtual Environment — an isolated Python installation for a project |
| **systemd** | Linux init system and service manager controlling daemons |
| **Ansible** | Automation tool for provisioning and configuration management |
| **Kanban** | Visual workflow management system for tracking task states |
| **Triage** | Rapid classification of incoming requests to determine priority/routing |
| **Idempotent** | An operation that produces the same result whether run once or multiple times |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:06 PM EST.*
