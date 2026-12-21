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
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "restart" route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The payload is constructed with `urllib.request`—no third-party HTTP libraries are required.

Key configuration points:

- **Timeout**: 2.5 seconds on the `urlopen` call, ensuring the router never blocks the pipeline.
- **Token limit**: `max_tokens: 6` keeps the fallback inference cheap and fast.
- **Temperature**: `0.0` for deterministic classification.
- **Prompt truncation**: User prompts are capped at 500 characters in the LLM fallback payload.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool surface. Recent changes include updates to `architect_ops.py` and `dom_verify.py`. Each module exposes functions that the AI agent can invoke as discrete operations—file reads/writes, git commits, root-cause analysis, domain verification, replay gating, state locking, contract validation, and heartbeat monitoring.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The AST Mapper runs under a dedicated system user (`raphael`) with a Python virtual environment at `/opt/raphael-mapper/venv`. The TTS server uses the Piper voice engine with the `en_US-amy-medium` model and depends on system packages including `ffmpeg`, `yt-dlp`, `espeak-ng`, and `python3-venv`.

## Deployment & Wiring

### Ansible Playbooks

Three primary playbooks govern Raphael service deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates the `raphael` system user, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the AST/Web Contract Mapper on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`), installs system dependencies via `apt`, sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the ONNX voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, handling the core orchestration layer.

### Port Assignments

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | via `ROUTER_URL` | HTTP |

### Systemd Integration

Services are managed as systemd units. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. The `raphael` user is configured as a system account with `/usr/sbin/nologin` shell and no home directory, following security hardening practices.

### Guardrails Summary

The registry enforces guardrails at multiple layers:

1. **Routing guardrails** — The triage cascade prevents misrouted prompts from consuming expensive model resources. Short conversational messages never hit the 32B model.
2. **Tool guardrails** — Each kanban tool module operates within its domain boundary. State locking (`state_lock.py`) and replay gating (`replay_gate.py`) prevent conflicting or duplicate operations.
3. **Contract guardrails** — `contract_ops.py` and `dom_verify.py` validate that outputs conform to expected schemas before they reach the user or downstream systems.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B+) that process routed prompts. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, used here for the Piper TTS voice model. |
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response. |
| **RCA** | Root Cause Analysis — diagnosing the fundamental reason behind a failure or anomaly. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:06 PM EST.*
