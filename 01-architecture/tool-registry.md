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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥ 601 chars | 32B+ model |

## Configuration & Components

### Router Triage Decision Layers

`router_triage.py` evaluates prompts through a strict cascade—first match wins:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Prompt length gate** — Any prompt ≥ 601 characters is unconditionally routed to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT heuristic** — Prompts of ≤ 4 words that contain no known hostnames or file extensions default to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `status`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log` route to CODE.
6. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Hard fallback** — On any exception or empty response, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | Distributed state locking |
| `architect_ops.py` | Architecture-level planning ops |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Key Config Values

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |

### Ansible Playbooks

Three key playbooks handle deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to a configurable worker (default `thinkpad-p53`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and Python tooling. Sets up Piper with the `en_US-amy-medium` voice model under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under its own systemd unit. The mapper service (`raphael-mapper`) is configured with:
- **User**: `raphael` (system user, no login shell)
- **Install dir**: `/opt/raphael-mapper`
- **Ownership**: `raphael:raphael`, mode `0755`

The TTS service runs under the deploying user (default `maynard`) with its working directory at `/opt/raphael-tts` and Piper binaries at `/opt/piper`.

### Guardrails Summary

The registry enforces guardrails at multiple levels:
- **Routing guardrails** — No prompt reaches a heavyweight model without triage. The 601-character gate and keyword cascade prevent misrouting.
- **Tool guardrails** — Kanban modules like `replay_gate.py` and `state_lock.py` prevent duplicate or conflicting operations.
- **Latency guardrails** — The 2.5-second timeout on the LLM fallback ensures triage never blocks the pipeline indefinitely.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. The homelab uses Piper for this. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code, used for static analysis and mapping. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B parameters) that power the routing and response tiers. |
| **vLLM** | A high-performance inference engine for serving LLMs locally. |
| **Ollama** | A local LLM serving tool that runs models like `qwen2.5-3b-instruct` on commodity hardware. |
| **systemd** | The init system and service manager on Linux; it starts,

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:10 AM EST.*
