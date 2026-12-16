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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, *systemd* force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword triggers** — Words like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *service*, *gpu*, *restart* force CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unrecognised response, the strategy keyword list is re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL` and communicates via a standard OpenAI-compatible `/chat/completions` endpoint. Key parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Model | `qwen2.5-3b-instruct` | Lightweight local classifier |
| `max_tokens` | 6 | Only needs one word back |
| `temperature` | 0.0 | Deterministic classification |
| Timeout | 2.5 s | Hard cap on triage latency |
| Prompt truncation | 500 chars | Keeps payload small |

The system prompt instructs the model to reply with **only one word**: `CHAT`, `CODE`, or `STRATEGY`. The parser scans the response for the first matching tier string, making it resilient to minor formatting noise.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. These cover the full operational surface: file CRUD, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architecture decisions, contract management, and heartbeat monitoring.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible playbooks:

| Service | Host | Port | Install Path |
|---------|------|------|--------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) runs as a systemd service under a dedicated `raphael` system user (nologin shell, no home directory). It uses a Python virtual environment at `/opt/raphael-mapper/venv` and listens on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys on the Ubuntu compute node (default target: `thinkpad-p53`). It installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `python3-pip`. It uses the **Piper** TTS engine with the `en_US-amy-medium` voice model, downloaded from Hugging Face as ONNX weights and a companion JSON config. The Piper installation lives at `/opt/piper`, and the TTS pipeline at `/opt/raphael-tts`.

## Deployment & Wiring

### Ansible Playbooks

All Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates the `raphael` system user, sets up `/opt/raphael-mapper` with a venv, installs Python dependencies, and configures a systemd unit (`raphael-mapper.service`) on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker` variable). Installs apt dependencies, downloads the Piper voice model via base64-encoded URLs, and sets up the TTS pipeline.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | via `ROUTER_URL` | HTTP (local) |

### Systemd Integration

Services run under dedicated system users with `nologin` shells. The `raphael-mapper` service user is created with `create_home: false` and `system: true`, following homelab security conventions. Each service has its own systemd unit file deployed by the corresponding Ansible playbook.

### Guardrails Summary

The registry enforces guardrails at multiple levels:

- **Routing guardrails** — Explicit `@mention` overrides prevent misclassification. The 601-character threshold auto-escalates long prompts to STRATEGY.
- **Latency guardrails** — The 2.5-second timeout and 500-character truncation ensure triage never becomes a bottleneck.
- **Fallback guardrails** — If the LLM classifier fails, the system falls back to keyword matching, then defaults to CODE (the safest middle tier).
- **Tool-level guardrails** — Modules like `replay_gate.py` and `state_lock.py` prevent duplicate or conflicting operations at the execution layer.

## Learning Corner: Acronyms (TLAs)

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:09 AM EST.*
