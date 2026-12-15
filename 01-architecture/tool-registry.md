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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible, multi-file surgery | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters force STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames, file extensions, or tool targets, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, `wiki`, `rag` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single configuration value:

- **`ROUTER_URL`** — Imported from `config.py`, this is the base URL of the local inference server (e.g., an Ollama or vLLM endpoint) that serves `qwen2.5-3b-instruct`. The triage module POSTs to `{ROUTER_URL}/chat/completions` using the OpenAI-compatible chat completions API format.

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The response parser scans the returned text for these tier keywords, making it resilient to minor formatting variations.

### Kanban Tool Modules

The tool modules under `ee-kanban-runner/app/tools/` are the execution layer. Each module encapsulates a specific capability:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/list operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |

These modules are invoked by the AI agent runtime after routing has determined which tier and model should handle the request. The guardrails ensure that tool access is scoped to the capabilities appropriate for each tier—CHAT-tier requests never trigger file or git operations, while STRATEGY-tier requests can invoke the full toolchain.

## Deployment & Wiring

### Playbook: Raphael AST Repo & Web Contract Mapper

The `deploy_mapper.yml` playbook deploys the Raphael AST Repo and Web Contract Mapper to `orin-nano`:

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service name | `raphael-mapper` |
| Service user | `raphael` (system user, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Service port | `8003` |

The playbook creates a dedicated system user (`raphael`), sets up the install directory with `0755` permissions, creates a Python virtual environment, and installs mapper dependencies. The service runs under systemd with the `raphael` user.

### Playbook: Raphael TTS Server

The `deploy_raphael_tts_ubuntu.yml` playbook deploys the Text-to-Speech pipeline:

| Setting | Value |
|---------|-------|
| Host | `thinkpad-p53` (default worker) |
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt include `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, and `curl`. The TTS server uses Piper for ONNX-based speech synthesis with the Amy medium voice model, downloaded from Hugging Face.

### Playbook: AI Master

The `deploy_ai_master.yml` playbook handles deployment of the AI master service, including systemd unit file creation and configuration. This is the primary orchestration service that ties together the router triage, tool registry, and inference endpoints.

### Port Summary

| Service | Port | Host |
|---------|------|------|
| Raphael Mapper | `8003` | `orin-nano` |
| Inference (router) | Configured via `ROUTER_URL` | Local endpoint |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLD (Top-Level Domain)** — The suffix of a domain name (e.g., `.com`, `.org`, `.io`). Domain verification (`dom_verify.py`) checks that DNS records resolve correctly.
- **AST (Abstract Syntax Tree)** — A tree representation of the syntactic structure of source code. The Raphael AST Mapper parses code into ASTs for structural analysis.
- **TTS (Text-to-Speech)** — Technology that converts written text into spoken audio. The Raphael TTS server uses Piper for ONNX-based synthesis.
- **ONNX (Open Neural Network Exchange)** — An open

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:41 AM EST.*
