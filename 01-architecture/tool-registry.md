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

### Router Triage Logic (`router_triage.py`)

The classifier follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY.
2. **Prompt length heuristic** — Prompts ≥ 601 characters are automatically escalated to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `rag`, `wiki` route to CODE.
6. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no match, the classifier defaults to STRATEGY if strategy keywords are present, otherwise CODE.

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without code changes.

### Kanban Tool Modules

Located at `ee-kanban-runner/app/tools/`, these modules are the executable layer:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/URL verification checks |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |

These tools are invoked by the AI agent after routing. The recent change to `git_ops.py` (tracked in recent changes) indicates active development on the git operations layer.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael's supporting services are deployed via Ansible playbooks in `homelab-iac/`:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `/opt/raphael-tts` |

**Raphael AST Mapper** (`deploy_mapper.yml`):
- Runs as system user `raphael` with `/usr/sbin/nologin` shell.
- Creates a Python venv at `/opt/raphael-mapper/venv`.
- Listens on port **8003**.
- Deployed to `orin-nano` with `become: true`.

**Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`):
- Targets `thinkpad-p53` by default (configurable via `target_worker` variable).
- Runs under the `maynard` user (or `ansible_user`).
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Uses **Piper** TTS engine with voice model `en_US-amy-medium` (ONNX format).
- Piper binaries installed to `/opt/piper`; TTS pipeline to `/opt/raphael-tts`.

**AI Master** (`deploy_ai_master.yml`):
- Deploys the main AI orchestration service with a systemd unit file.
- The systemd unit is copied to the target host's systemd directory for service management.

### Port & Network Summary

| Service | Hostname | Port |
|---------|----------|------|
| AST Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | varies |
| Router Inference | local endpoint | via `ROUTER_URL` |

The router triage module communicates with the inference endpoint over HTTP using `urllib.request` with a 2.5-second timeout, ensuring fast failover without blocking the dispatch pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of faults. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **LLM** | Large Language Model — AI model capable of understanding and generating text. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times. |
| **Systemd** | The init system and service manager on modern Linux distributions. |
| **Venv** | Python virtual environment — an isolated directory for Python packages. |
| **Tier** | A classification level (CHAT/CODE/STRATEGY) determining which model handles a request. |
| **Guardrails** | Constraints and rules that prevent AI

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:45 PM EST.*
