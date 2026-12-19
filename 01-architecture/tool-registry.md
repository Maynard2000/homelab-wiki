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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers; otherwise it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single configuration value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before sending to keep inference fast.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory contains the executable tool suite. Recent additions include:

- **`architect_ops.py`** — Architect-level operations for system design tasks.
- **`contract_ops.py`** — Contract operations for managing inter-service agreements and interfaces.

These modules are invoked by the AI agent after routing. They handle the actual work: reading/writing files, executing git commands, performing root-cause analysis, verifying domain state, gating replays, locking state, and emitting heartbeats.

### Guardrails

The registry enforces several guardrails:

- **Single-tier assignment** — Every prompt resolves to exactly one tier; no multi-tier fan-out.
- **Deterministic fallback** — The LLM call uses `temperature: 0.0` to eliminate randomness.
- **Timeout ceiling** — The inference call has a hard 2.5-second timeout; failures fall through to keyword-based defaults.
- **Prompt truncation** — Input is capped at 500 characters for the LLM call to bound latency.
- **Length-based escalation** — Prompts ≥601 characters automatically escalate to STRATEGY, preventing long architectural discussions from landing on a small model.

## Deployment & Wiring

### Service Deployment

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks. Key deployment targets:

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | raphael-mapper (AST Repo & Web Contract Mapper) | 8003 |
| `thinkpad-p53` | raphael-tts (TTS Server & Pipeline) | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as a systemd service on port **8003**.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on the Ubuntu compute node (default: `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with the `en_US-amy-medium` voice model.
- Installs to `/opt/raphael-tts` with Piper binaries in `/opt/piper`.

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file. This is the primary orchestration service that ties the router triage to the kanban tool modules.

### Network Wiring

The router triage communicates with the local inference endpoint via HTTP POST to `{ROUTER_URL}/chat/completions` using a standard OpenAI-compatible API format. No external network calls are made—everything stays on the local network or localhost.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model that generates text responses; in this context, local models like qwen2.5. |
| **systemd** | The init system and service manager on Linux; controls how services start, stop, and restart. |
| **Ansible** | An automation tool that deploys and configures servers using YAML playbooks. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **CHAT tier** | The simplest routing tier for greetings, acknowledgments, and casual conversation. |
| **CODE tier** | The middle routing tier for single-file scripts

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:14 AM EST.*
