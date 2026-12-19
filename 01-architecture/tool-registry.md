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
3. **Short-prompt CHAT heuristic** — Prompts of ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; otherwise it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads `ROUTER_URL` from `config.py`, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Prompts are truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and replay |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Heartbeat/health monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request`.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout; failures silently fall through to the keyword-based final fallback.
- **Prompt truncation** — Input is capped at 500 characters for the LLM call to prevent runaway token usage.
- **Deterministic output** — `temperature: 0.0` and `max_tokens: 6` ensure the triage model produces a single predictable word.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | varies |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and registers the `raphael-mapper` systemd service on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline to a target worker (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from HuggingFace.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under the `raphael` system user. The mapper service (`raphael-mapper`) is configured with `become: true` in Ansible to ensure proper privilege escalation during installation. The TTS pipeline runs under the deploy user (`maynard` by default) with its own virtual environment.

### Inference Endpoint

The router triage module communicates with the local inference server via the `ROUTER_URL` environment variable, hitting the `/chat/completions` endpoint with an OpenAI-compatible JSON payload. This endpoint is served by `qwen2.5-3b-instruct` running locally, keeping all triage traffic on-network with no external API calls.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **Kanban** | A visual task management system; here it refers to the task runner that executes AI-driven workflows. |
| **RCA** | Root-Cause Analysis — systematic diagnosis of the underlying cause of a problem.

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:05 PM EST.*
