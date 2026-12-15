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

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE match** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag`, and `search` route to CODE.
5. **Local model fallback** — For anything still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the model call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to STRATEGY or CODE.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without touching triage logic.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael's supporting services are deployed through dedicated Ansible playbooks in `homelab-iac/`:

| Service | Host | Port | Playbook |
|---------|------|------|----------|
| Raphael AST Mapper | `orin-nano` | 8003 | `deploy_mapper.yml` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `deploy_raphael_tts_ubuntu.yml` |
| AI Master | — | — | `deploy_ai_master.yml` |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and installs mapper dependencies. The service runs on **port 8003** under systemd.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Piper voice pipeline. Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` ONNX voice model from Hugging Face. Targets `thinkpad-p53` by default (configurable via `target_worker` variable).

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file. This is the primary orchestration service that ties into the router triage pipeline.

### Port & Network Summary

| Service | Hostname | Port |
|---------|----------|------|
| AST Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | varies |
| AI Master | per inventory | per unit |

All services run under dedicated system users with `become: true` privilege escalation. The router triage module itself is not a standalone service—it's imported by the AI Master process and called inline during prompt dispatch.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault or failure |
| **AST** | Abstract Syntax Tree — structural representation of source code used for static analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RAG** | Retrieval-Augmented Generation — technique where relevant documents are fetched and injected into a prompt to improve accuracy |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters |
| **systemd** | The default init system and service manager on most Linux distributions; manages daemons, startup, and logging |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML playbooks |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and packages |
| **idempotency** | The property of an operation that can be applied multiple times without changing the result beyond the initial application |
| **triage** | The process of quickly classifying and prioritizing incoming requests (borrowed from medical terminology) |
| **`@mention`** | A routing override syntax where a user explicitly names a model tier (e.g., `@32b`) to bypass automatic classification |
| **Kanban** | A workflow management method using visual boards and cards to track work items through stages |
| **Piper** | A fast, local neural TTS system optimized for edge deployment |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:39 PM EST.*
