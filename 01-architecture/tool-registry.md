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

### Routing Decision Layers (in order)

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Prompt length gate** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
5. **Tool/CODE keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **Local model fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
7. **Final fallback** — If the model call fails or returns an unrecognised response, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL` and communicates via a standard OpenAI-compatible `/chat/completions` endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key configuration values:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| `max_tokens` | 6 | Limits response to single word |
| `temperature` | 0.0 | Deterministic classification |
| `timeout` | 2.5s | Prevents triage bottleneck |
| Prompt truncation | 500 chars | Caps input to fallback model |

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module invoked by the AI agent after routing. These modules handle the actual execution—file manipulation, git operations, diagnostics, state management, and heartbeat monitoring. The tool registry acts as the guardrail layer ensuring only the correct tools are available to each tier.

### Guardrails

- **Single-tier enforcement** — Every prompt resolves to exactly one tier; no multi-tier dispatch.
- **Deterministic fallback** — Temperature 0.0 and minimal token limits prevent hallucinated routing decisions.
- **Timeout protection** — The 2.5-second timeout ensures triage never becomes a bottleneck; failures default to CODE.
- **Mention supremacy** — Explicit `@mention` tags always override keyword and model-based classification.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Deployment Playbooks

The Raphael ecosystem is deployed via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, installs to `/opt/raphael-mapper`, sets up a Python venv, and configures a systemd service (`raphael-mapper`) on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline to a compute node (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up Piper TTS with the `en_US-amy-medium` voice model, and configures the service under `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

All Raphael services run as systemd units under a dedicated `raphael` system user with `/usr/sbin/nologin` shell and no home directory. Services are installed to `/opt/` paths and managed via standard `systemctl` commands.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative code (e.g., Ansible) |
| **Kanban** | A workflow visualisation method; here refers to the task runner framework |
| **Triage** | Rapid classification of incoming requests to determine priority and routing |
| **Guardrails** | Constraints that prevent AI systems from taking unintended or unsafe actions |
| **Venv** | Python virtual environment — an isolated directory for Python dependencies |
| **Systemd** | The init system and service manager on Linux; manages daemons and services |
| **Piper** | A fast, local neural TTS system optimised for edge deployment |
| **`@mention`** | An explicit tag in a prompt (e.g., `@32b`) that overrides automatic routing |
| **Tier** | A routing classification level (CHAT, CODE, STRATEGY) determining model and tool access |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:37 PM EST.*
