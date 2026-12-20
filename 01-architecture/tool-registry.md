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
| CHAT | Greetings, `@router`, `@3b`, short msgs ≤4 words | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git/file ops | 14B-class model |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE heuristic** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; otherwise defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads `ROUTER_URL` from `config.py`, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` exposes a focused capability:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay safety gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat checks |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

This playbook deploys the Raphael mapper service on `orin-nano`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Steps**: Creates system user → creates install directory → sets up Python venv → installs mapper dependencies → deploys systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys the Raphael text-to-speech pipeline on the Ubuntu compute node (default: `thinkpad-p53`):

- **Raphael directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (ONNX format, downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User**: Inherits from `ansible_user` (default: `maynard`)

### AI Master Deployment (`deploy_ai_master.yml`)

The master AI service deploys with a systemd unit managed by Ansible. The playbook copies the systemd unit file to the target host and enables the service.

### Guardrails Summary

The registry enforces guardrails at multiple layers:

- **Routing guardrails**: Tier classification prevents low-complexity prompts from consuming expensive model resources.
- **Tool guardrails**: `replay_gate.py` and `state_lock.py` prevent unsafe concurrent operations.
- **Contract guardrails**: `contract_ops.py` and `dom_verify.py` validate outputs before execution.
- **Heartbeat guardrails**: `heartbeat_ops.py` monitors service health and triggers alerts on failures.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B+) that process routed prompts. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, used here for the Piper TTS voice model. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing path. |
| **Kanban** | A workflow management method; here it refers to the tool-runner architecture that executes discrete tasks. |
| **Systemd** | The init system and service manager on Linux; used to run Raphael services as persistent daemons. |
| **Ansible Playbook** | A YAML file defining automated deployment tasks

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:17 PM EST.*
