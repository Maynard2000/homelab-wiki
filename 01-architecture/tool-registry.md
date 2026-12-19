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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **STRATEGY keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **CODE tool triggers** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks STRATEGY triggers; otherwise defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call during task execution. Recent changes touched `architect_ops.py` and `trace_ops.py`, keeping the architect planning and trace-analysis capabilities current.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) installs to `/opt/raphael-mapper` under a dedicated `raphael` system user with a Python venv. The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) installs to `/opt/raphael-tts` with Piper voice synthesis using the `en_US-amy-medium` model, requiring `ffmpeg`, `yt-dlp`, `espeak-ng`, and related dependencies.

## Deployment & Wiring

### Ansible Playbooks

All Raphael services are deployed through Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user (`/usr/sbin/nologin`, no home), sets up `/opt/raphael-mapper` with a venv, and exposes the service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`), installs system packages via `apt`, sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the ONNX voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Ports & Networking

| Service | Hostname | Port |
|---------|----------|------|
| AST Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | default |
| Router Inference | local endpoint | via `ROUTER_URL` |

### Systemd Integration

Services run as systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. The `raphael` user on `orin-nano` is a system account with no login shell, ensuring services run in isolation.

### Guardrails Summary

- **Triage timeout**: 2.5 seconds max for the fallback LLM call.
- **Prompt truncation**: 500 characters sent to the classifier.
- **Deterministic fallback**: If the LLM fails, STRATEGY triggers are re-checked; otherwise CODE is the safe default.
- **Tool isolation**: Each kanban tool module operates independently, reducing blast radius on failure.
- **System user isolation**: Deployed services use dedicated system accounts with no shell access.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b). |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, used here for the Piper TTS voice. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a fault (`rca_ops.py`). |
| **RAG** | Retrieval-Augmented Generation — a technique where external knowledge is retrieved and injected into prompts. |
| **TTS** | Text-to-Speech — converting written text into spoken audio (Raphael TTS Server). |
| **Venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **Kanban** | A visual task management system; here it refers to the AI agent task runner and its tool modules. |
| **Tier** | A routing classification level (CHAT, CODE, STRATEGY) determining which model handles a prompt. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:17 AM EST.*
