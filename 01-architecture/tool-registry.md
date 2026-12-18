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

`router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read/write/create files on target hosts |
| `git_ops.py` | Clone, commit, push, branch management |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture planning & diagram ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat & health monitoring |

### Key Configuration

The router URL is imported from `config.py` (`ROUTER_URL`), pointing to the local inference server's `/chat/completions` endpoint. The triage system prompt is hardcoded in `TRIAGE_SYSTEM` and instructs the model to reply with exactly one word.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (configurable via `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and sets up the Piper voice engine with the `en_US-amy-medium` model.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

All deployed services run under systemd. The mapper and AI master playbooks copy unit files to the appropriate systemd directory and enable the services. The `raphael` system user runs with `/usr/sbin/nologin` shell and no home directory for security isolation.

### Wiring Summary

The triage router sits upstream of all model inference. Incoming prompts hit the router, get classified, and are dispatched to the appropriate model endpoint. The Kanban tool modules execute downstream—once a CODE or STRATEGY tier task is accepted, the relevant tool module performs the actual work (file edits, git pushes, diagnostics) on the target host.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **AST** | Abstract Syntax Tree — structural representation of source code used for analysis |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Venv** | Python Virtual Environment — isolated Python package environment |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation |
| **RAM** | Random Access Memory — volatile working memory in a computer |
| **Tier** | A classification level determining which model/toolchain handles a request |
| **Guardrails** | Rules and constraints that prevent unsafe or misrouted actions |
| **Dispatch** | Routing a request to the correct handler based on classification |
| **Heartbeat** | Periodic signal indicating a node is alive and responsive |
| **Replay Gate** | Security mechanism preventing reuse of intercepted valid transmissions |
| **State Lock** | Mechanism ensuring only one process modifies shared state at a time |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:47 PM EST.*
