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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`, timeout 2.5 seconds. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool layer. Recent changes touched three modules:

- **`architect_ops.py`** — Architect-level operations for multi-file surgery and system design tasks.
- **`contract_ops.py`** — Contract operations for managing inter-service agreements and API contracts.
- **`html_assembler.py`** — HTML assembly for rendering output artifacts.

These modules are invoked by the AI agent after routing. They operate on the homelab's file system, git repositories, and service endpoints.

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |

The **Raphael AST Mapper** (`deploy_mapper.yml`) creates a dedicated system user `raphael`, sets up a Python venv at `/opt/raphael-mapper/venv`, and runs as a systemd service on port 8003.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), and sets up Piper TTS with the `en_US-amy-medium` voice model under `/opt/piper`.

## Deployment & Wiring

### Ports & Endpoints

| Service | Hostname | Port | Protocol |
|---------|----------|------|----------|
| Raphael AST Mapper | `orin-nano` | 8003 | HTTP |
| Router inference | (local) | — | HTTP (via `ROUTER_URL`) |

### Systemd & Ansible Playbooks

All Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`, creates system user `raphael` with `/usr/sbin/nologin` shell, provisions `/opt/raphael-mapper` with a Python venv, and installs the mapper package.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (or `target_worker` override), installs apt dependencies, sets up `/opt/raphael-tts` and `/opt/piper`, downloads the ONNX voice model via base64-encoded URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Guardrails Summary

The registry enforces guardrails at multiple levels:

1. **Routing guardrails** — The waterfall classification prevents misrouted prompts. Explicit `@mention` always wins. The 601-character threshold auto-escalates long prompts to STRATEGY.
2. **Tool access guardrails** — Kanban tool modules (`state_lock.py`, `replay_gate.py`, `dom_verify.py`) enforce state consistency, replay protection, and domain verification before executing operations.
3. **Latency guardrails** — The 2.5-second timeout on the LLM fallback ensures triage never blocks indefinitely. The `max_tokens: 6` limit prevents runaway generation.
4. **Deployment guardrails** — Ansible playbooks use `become: true` for privilege escalation, dedicated system users with no login shell, and idempotent task definitions (`creates:` guards on venv creation).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **LLM** | Large Language Model — an AI model capable of understanding and generating text. |
| **ONNX** | Open Neural Network Exchange — an open format

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:28 PM EST.*
