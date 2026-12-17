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

`router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions (e.g., `ai-master`, `z170n`, `.py`, `.yml`), it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the system re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, edit files on target hosts |
| `git_ops.py` | Clone, commit, push, branch management |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection & parsing |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating & validation |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | High-level architecture planning ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat & health monitoring |

### Guardrails

- **Single-tier enforcement** — Every prompt resolves to exactly one tier; no multi-tier fan-out.
- **Timeout ceiling** — The LLM fallback call has a hard 2.5-second timeout.
- **Prompt truncation** — Only the first 500 characters of a prompt are sent to the triage model.
- **Deterministic fallback** — If all heuristics and the LLM fail, the system defaults to CODE (the safest middle tier).

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |
| Router Inference | Local endpoint | via `ROUTER_URL` |

### Ansible Playbooks

Three key playbooks manage deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as service `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up `/opt/raphael-tts` and `/opt/piper` with the `en_US-amy-medium` voice model downloaded from HuggingFace.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the target host's systemd directory. The mapper service runs under the dedicated `raphael` system user with `/usr/sbin/nologin` shell and no home directory, following least-privilege conventions.

### Configuration Reference

The router reads `ROUTER_URL` from `config.py`, which points to the local inference endpoint serving `qwen2.5-3b-instruct`. No external API keys or cloud dependencies are required for triage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering generation (e.g., qwen2.5, 14B, 32B variants). |
| **CHAT / CODE / STRATEGY** | The three routing tiers: CHAT for casual conversation, CODE for single-task tool execution, STRATEGY for complex multi-step planning. |
| **Kanban** | A task-tracking workflow system; here it refers to the runner that executes tool modules as discrete work items. |
| **RCA** | Root-Cause Analysis — systematic diagnosis of why a failure occurred. |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:13 PM EST.*
