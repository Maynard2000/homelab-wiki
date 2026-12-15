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
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Router Triage Decision Layers

The `classify_tier()` function in `router_triage.py` applies a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — For anything still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation operations |

### Key Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint. The triage system prompt (`TRIAGE_SYSTEM`) is hardcoded to enforce single-word classification output, keeping the fallback model call lightweight.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | default |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Runs as service `raphael-mapper` on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to a compute node (defaults to `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from HuggingFace.
- Runs under user `maynard` (or `ansible_user` override).

**`deploy_ai_master.yml`** handles systemd unit creation for the AI master service, copying the unit file to the appropriate systemd path.

### Guardrails Summary

- **No external dependencies** in triage — only `urllib` and `json`.
- **Timeout cap** of 2.5 seconds on the LLM fallback call.
- **Prompt truncation** at 500 characters for the fallback model to bound token usage.
- **Deterministic fallback** — if the LLM fails, the function never crashes; it re-evaluates strategy triggers and defaults to CODE.
- **State locking** (`state_lock.py`) and **replay gating** (`replay_gate.py`) prevent duplicate or conflicting tool executions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RCA** | Root Cause Analysis — systematic process of identifying the underlying fault behind a failure |
| **TTS** | Text-to-Speech — converting written text into audible speech using models like Piper |
| **AST** | Abstract Syntax Tree — structural representation of source code used for analysis and mapping |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models |
| **LLM** | Large Language Model — a neural network trained on text that can generate and classify language |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Idempotency** | Property ensuring repeated operations produce the same result without side effects |
| **Systemd** | Linux init system and service manager responsible for starting/stopping daemons |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Kanban** | Visual workflow management system used here to track AI agent task states |
| **Piper** | A fast, local neural TTS system optimized for edge deployment |
| **Waterfall** | Sequential decision pattern where each layer is checked in order until a match is found |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:22 PM EST.*
