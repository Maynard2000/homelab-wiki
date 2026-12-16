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

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE match** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, and `wiki` route to CODE.
5. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the model call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. The `trace_ops.py` module (recently updated) handles trace capture and retrieval. Other modules cover the full operational surface: file CRUD, git branching/merging, root-cause analysis workflows, domain verification, replay gating for idempotency, state locking to prevent concurrent mutations, and architect/contract operations for high-level planning.

### Key Configuration

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Fast classification |
| Timeout | 2.5 seconds | Latency guard |
| Max tokens | 6 | Single-word output |

## Deployment & Wiring

### Ports & Services

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks:

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | raphael-mapper | 8003 |
| `thinkpad-p53` | raphael-tts | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. It creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. The service runs under systemd.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS server and pipeline on the Ubuntu compute node (default target: `thinkpad-p53`). It installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` voice model from HuggingFace.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Systemd Integration

All Raphael services run as systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. Services run under dedicated system users with minimal privileges (`/usr/sbin/nologin` shell, no home directory).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **AST** | Abstract Syntax Tree — structured representation of source code |
| **RCA** | Root Cause Analysis — systematic diagnosis of fault origins |
| **CRUD** | Create, Read, Update, Delete — basic data operations |
| **JSON** | JavaScript Object Notation — lightweight data interchange format |
| **venv** | Python virtual environment — isolated package installation |
| **systemd** | Linux init system and service manager |
| **Ansible** | Automation tool for provisioning and configuration management |
| **Kanban** | Visual workflow management system for tracking task states |
| **Triage** | Rapid classification/prioritization of incoming requests |
| **Idempotency** | Property where repeated operations produce the same result |
| **`@mention`** | Explicit routing directive in a prompt (e.g., `@router`, `@tactician`) |
| **Guardrails** | Constraints preventing unsafe or misrouted operations |
| **Registry** | Central catalog of available tools and routing rules |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:09 PM EST.*
