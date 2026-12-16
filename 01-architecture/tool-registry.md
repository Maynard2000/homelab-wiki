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

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Length heuristic** — Any prompt ≥ 601 characters is automatically escalated to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
6. **LLM fallback** — If all heuristics miss, the prompt is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns an unparseable result, the strategy triggers are re-checked; anything remaining defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture planning & diagram ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat & health monitoring |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local OpenAI-compatible inference endpoint.
- **Triage system prompt** — Hardcoded in `TRIAGE_SYSTEM`; instructs the 3B model to reply with exactly one word.
- **Timeout** — 2.5 seconds on the LLM fallback call, ensuring the router never blocks the pipeline.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs under `become: true` with systemd integration.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to a configurable worker (default: `thinkpad-p53`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and `piper` voice models (`en_US-amy-medium`). Uses base64-encoded HuggingFace URLs for ONNX model downloads.
- **`deploy_ai_master.yml`** — Deploys the core AI master service with systemd unit file management.

### Systemd Integration

All deployed services use systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the target host and enables them. The mapper service runs as the `raphael` system user with `/usr/sbin/nologin` shell and no home directory, following least-privilege conventions.

### Wiring Summary

The router triage sits at the entry point of the AI pipeline. Every prompt hits `classify_tier()` first, which returns a single tier string. The dispatcher then routes to the appropriate model endpoint and, if needed, loads the relevant tool modules from `ee-kanban-runner/app/tools/` for execution. The Ansible playbooks ensure each downstream service (mapper, TTS, AI master) is deployed consistently across nodes with proper user isolation and systemd lifecycle management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, grounding its output in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. The homelab uses Piper for local TTS. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **LLM** | Large Language Model — a neural network trained on massive text corpora to generate and understand language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages, preventing dependency conflicts. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages (e.g., todo → in-progress → done).

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:03 PM EST.*
