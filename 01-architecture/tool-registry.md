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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think` | 32B/35B-class model |

### Routing Decision Flow

The `classify_tier()` function evaluates prompts through a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the configured `ROUTER_URL` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no recognizable tier, the function re-checks strategy triggers; otherwise it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference endpoint's `/chat/completions` path. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The request is capped at 6 tokens with zero temperature for deterministic classification.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write operations |
| `git_ops.py` | Git commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain verification checks |
| `replay_gate.py` | Replay gating controls |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architect-level operations |
| `contract_ops.py` | Contract operations |

### Guardrails

- **No external HTTP dependencies** in triage—only `urllib.request` to the local endpoint.
- **Prompt truncation** at 500 chars for the LLM fallback prevents token blowout.
- **Timeout of 2.5 seconds** on the inference call ensures the router never blocks indefinitely.
- **Deterministic fallback** — if the LLM is unreachable, the system falls back to keyword matching rather than failing open.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks from `homelab-iac`:

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | raphael-mapper (AST Repo & Web Contract Mapper) | 8003 |
| `thinkpad-p53` | raphael-tts (TTS Server & Pipeline) | — |

The `deploy_mapper.yml` playbook provisions the `raphael-mapper` service on `orin-nano`: it creates a system user (`raphael`), sets up `/opt/raphael-mapper`, builds a Python venv, and installs dependencies. The service runs under systemd.

The `deploy_raphael_tts_ubuntu.yml` playbook targets `thinkpad-p53` (configurable via `target_worker` variable) and installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. It deploys Piper TTS with the `en_US-amy-medium` voice model to `/opt/raphael-tts`.

The `deploy_ai_master.yml` playbook handles the main AI master service deployment with systemd unit configuration.

### Port & Service Summary

| Service | Host | Port | Dir |
|---------|------|------|-----|
| raphael-mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| raphael-tts | `thinkpad-p53` | — | `/opt/raphael-tts` |
| ai-master | (per playbook) | — | (systemd managed) |

### Known Hostnames in Routing

The triage module recognizes these hostnames as CODE-tier indicators: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of a fault. |
| **LLM** | Large Language Model — AI model capable of understanding and generating text. |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents before generating a response. |
| **Triage** | Rapid classification/prioritization of incoming requests to the appropriate handler. |
| **Guardrails** | Safety constraints that prevent a system from taking unintended or unsafe actions. |
| **Systemd** | Linux init system and service manager responsible for starting/stopping daemons. |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks. |
| **Kanban** | Visual workflow management system; here refers to the task-tracking runner

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:00 PM EST.*
