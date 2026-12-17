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

### Router Triage Decision Flow

`router_triage.py` evaluates prompts through a strict waterfall:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read/write/edit files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace capture & replay |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Guard against replaying stale actions |
| `state_lock.py` | Prevent concurrent conflicting edits |
| `architect_ops.py` | High-level architecture change orchestration |
| `contract_ops.py` | API contract validation |
| `heartbeat_ops.py` | Service liveness & health pings |

### Key Config Values

- **`ROUTER_URL`** — Imported from `config.py`; points to the local OpenAI-compatible inference endpoint.
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback LLM, instructing it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.
- **Prompt truncation** — Only the first 500 characters of the user prompt are sent to the fallback model, keeping inference fast.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service (`raphael-mapper`).
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to a configurable worker (default: `thinkpad-p53`). Installs system deps (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` ONNX voice model from HuggingFace.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

All deployed services run under systemd with dedicated system users (`nologin` shell, no home directory). The playbooks use `become: true` for privilege escalation and `become_user` for running application-level tasks as the service account.

### Guardrails Summary

- **No external API calls** in triage — everything stays on the local network.
- **Timeout enforcement** — 2.5-second hard timeout on the LLM fallback call.
- **Deterministic fallback** — If the LLM is unreachable, the waterfall's keyword triggers still produce a valid tier.
- **State locking** (`state_lock.py`) prevents agents from making conflicting simultaneous changes.
- **Replay gating** (`replay_gate.py`) blocks re-execution of actions that have already been completed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **systemd** | The init system and service manager on most Linux distributions; manages how daemons start, stop, and restart. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Kanban** | A visual task management method; here it refers to the task queue system that drives AI agent work items. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:47 PM EST.*
