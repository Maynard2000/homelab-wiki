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

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE match** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, `wiki`, `rag`, and `search` route to CODE.
5. **Local model fallback** — For anything still ambiguous, the router sends a JSON payload to `ROUTER_URL/chat/completions` using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the model call fails or returns nothing parseable, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. Recent changes to `trace_ops.py` indicate active development on trace-level observability tooling. The modules cover the full operational surface: file CRUD, git workflows, root-cause analysis, domain verification, replay gating, state locking, architecture planning, and contract enforcement.

### Key Configuration Values

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Lightweight classifier |
| Timeout | 2.5 seconds | Max triage latency |
| Max tokens | 6 | Single-word tier response |
| Temperature | 0.0 | Deterministic classification |

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across multiple hosts using dedicated Ansible playbooks:

| Host | Service | Port | Playbook |
|------|---------|------|----------|
| `orin-nano` | raphael-mapper | 8003 | `deploy_mapper.yml` |
| `thinkpad-p53` | raphael-tts | — | `deploy_raphael_tts_ubuntu.yml` |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) deploys to `orin-nano` under `/opt/raphael-mapper`, running as a dedicated system user `raphael` with `/usr/sbin/nologin` shell. It creates a Python virtual environment and installs mapper dependencies. The service listens on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to the Ubuntu compute node (defaulting to `thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. The TTS pipeline uses the **Piper** voice engine with the `en_US-amy-medium` ONNX voice model, installed under `/opt/piper`. The service directory is `/opt/raphael-tts`.

### Systemd Integration

Services are managed via systemd units deployed through Ansible's `ansible.builtin.copy` module. The `deploy_ai_master.yml` playbook handles the systemd unit file creation for the AI master service, ensuring each Raphael component runs as a persistent, restartable daemon.

### Port Summary

| Service | Port | Host |
|---------|------|------|
| Raphael Mapper | 8003 | `orin-nano` |
| Triage endpoint | Via `ROUTER_URL` | Local inference |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of faults. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Systemd** | The init system and service manager on modern Linux distributions. |
| **Ansible** | An automation tool for configuration management and application deployment. |
| **`@mention`** | A prefix in a prompt (e.g., `@14b`) that explicitly overrides automatic tier routing. |
| **Triage** | The process of classifying and prioritizing incoming requests before processing. |
| **Guardrails** | Constraints and rules that prevent AI agents from taking unauthorized or unsafe actions. |
| **Registry** | A central catalog or dispatch point where tools and routes are registered and resolved. |
| **Replay Gating** | A mechanism that controls whether a previous action or response can be re-executed. |
| **State Lock** | A concurrency control mechanism preventing simultaneous conflicting operations. |
| **Contract Ops** | Operations that enforce agreed-upon interfaces or schemas between system components. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:42 PM EST.*
