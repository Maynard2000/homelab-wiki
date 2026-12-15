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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B/35B-class model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Fallback LLM call** — A JSON payload is sent to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` serves a distinct operational domain:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/search files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

The mapper service (`raphael-mapper`) runs on `orin-nano` under a dedicated system user `raphael` with `/usr/sbin/nologin` shell, installed to `/opt/raphael-mapper` with its own Python virtual environment. The TTS pipeline deploys to `thinkpad-p53` (or a configurable `target_worker`), installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model (`en_US-amy-medium`) to `/opt/raphael-tts`.

## Deployment & Wiring

### Ansible Playbooks

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (default) or any `target_worker`. Installs system packages (`ffmpeg`, `yt-dlp`, `python3-venv`, `espeak-ng`, `curl`), downloads the Piper ONNX voice model from Hugging Face, and configures the TTS pipeline at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file copied to the target host.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Inference (triage) | local | via `ROUTER_URL` |

### Guardrails

- The triage classifier never routes to an unknown tier; every path resolves to CHAT, CODE, or STRATEGY.
- The LLM fallback has a hard **2.5-second timeout**; on failure, the system defaults to STRATEGY (if strategy keywords match) or CODE.
- The `state_lock.py` module prevents concurrent tool execution conflicts.
- The `replay_gate.py` module blocks duplicate or replayed requests.
- The `contract_ops.py` module enforces operational contracts between agents and tools.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses. |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation, often used for AI inference. |
| **IP** | Internet Protocol — the addressing system (e.g., `192.168.1.x`) that identifies devices on a network. |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data exchange. |
| **LLM** | Large Language Model — an AI model trained on text to generate and classify language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:48 AM EST.*
