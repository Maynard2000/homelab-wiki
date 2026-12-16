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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Triage Decision Layers (in order)

The `classify_tier()` function in `router_triage.py` evaluates prompts through a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames, file extensions, or infrastructure targets (e.g., `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`), it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `dimm`, `motherboard`, `spec`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `discover`, `service`, `node`, `gpu`, `display`, `result`, `detail`, `show`, `output`, `list` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. On failure, the function falls back to a final keyword check, defaulting to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. The recent addition of `heartbeat_ops.py` extends the registry with health-monitoring and liveness-check capabilities, ensuring long-running kanban tasks can report status and detect stale or hung operations.

## Deployment & Wiring

### Service Deployments

Raphael-related services are deployed via Ansible playbooks targeting specific homelab hosts:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `/opt/raphael-tts` |

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install directory → sets up Python venv → installs mapper dependencies. Runs with `become: true` for privilege escalation.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (configurable via `ansible_user`)
- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from HuggingFace)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **ONNX model and JSON config** are fetched via base64-encoded URLs pointing to the `rhasspy/piper-voices` repository.

### AI Master Deployment (`deploy_ai_master.yml`)

The AI master service is deployed with a systemd unit file, ensuring the core Raphael inference and orchestration layer starts on boot and restarts on failure.

### Router Triage Wiring

The `router_triage.py` module imports `ROUTER_URL` from a local `config.py` and communicates with the inference endpoint via `urllib.request`—no external HTTP libraries required. The triage call uses a 2.5-second timeout, making it suitable for synchronous request handling in the dispatch pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models |
| **LLM** | Large Language Model — the AI model that generates text responses |
| **Kanban** | A visual task-management system using boards and cards to track work items through stages |
| **RCA** | Root Cause Analysis — the process of identifying the fundamental reason for a fault or failure |
| **Systemd** | The init system and service manager on Linux that controls how programs start, stop, and restart |
| **Ansible** | An automation tool that deploys and configures systems using YAML-based playbooks |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts |
| **Triage** | The act of quickly classifying and prioritizing incoming requests (borrowed from medical terminology) |
| **Guard

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:07 PM EST.*
