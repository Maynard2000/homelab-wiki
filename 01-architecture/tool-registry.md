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

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — Prompts ≤4 words with no known target keywords (hostnames, file extensions) default to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, re-checks strategy triggers; defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key configuration constants:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `ROUTER_URL` | (from config) | Local inference endpoint |
| `max_tokens` | 6 | Limits fallback model output |
| `temperature` | 0.0 | Deterministic classification |
| `timeout` | 2.5s | Hard latency ceiling |
| Prompt truncation | 500 chars | Keeps payload small |

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` exposes a focused capability:

- **`file_ops.py`** — Read, write, list, and manipulate files on target nodes.
- **`git_ops.py`** — Clone, pull, commit, push, and diff operations.
- **`rca_ops.py`** — Root-cause analysis workflows for incident diagnosis.
- **`trace_ops.py`** — Distributed trace retrieval and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay gating to prevent duplicate or stale actions.
- **`state_lock.py`** — State locking to prevent concurrent conflicting operations.
- **`architect_ops.py`** — High-level architecture planning and multi-file surgery.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Node health and heartbeat monitoring.

## Deployment & Wiring

### Ansible Playbooks

Raphael's supporting services are deployed via dedicated Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Port | Service |
|----------|------------|------|---------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | `raphael-mapper` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | — | `raphael-tts` |
| `deploy_ai_master.yml` | (varies) | — | `ai-master` |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

Deploys to `orin-nano` on port **8003**. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and installs mapper dependencies. Runs as a systemd service named `raphael-mapper`.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

Deploys to `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`. Sets up Piper TTS with the `en_US-amy-medium` voice model, downloading ONNX weights from Hugging Face. Install directory: `/opt/raphael-tts` with Piper at `/opt/piper`.

### AI Master (`deploy_ai_master.yml`)

Deploys the core AI master service with a systemd unit file. This is the primary orchestration service that the router triage feeds into after classification.

### Port & Service Summary

| Service | Host | Port | Dir |
|---------|------|------|-----|
| `raphael-mapper` | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| `raphael-tts` | `thinkpad-p53` | — | `/opt/raphael-tts` |
| `ai-master` | (varies) | — | (systemd) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. Raphael uses Piper TTS for this. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a machine learning model trained on vast text data to understand and generate human-like

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:31 AM EST.*
