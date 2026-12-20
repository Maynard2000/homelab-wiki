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

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length gate** — Prompts ≥601 characters are forced to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` → STRATEGY.
4. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Words like `hardware`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` → CODE.
6. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Default fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt is hardcoded in `TRIAGE_SYSTEM` and instructs the model to reply with exactly one word. The payload is constructed with `urllib.request`—no third-party HTTP libraries are used.

Key configuration points:

- **`ROUTER_URL`** — Base URL of the local OpenAI-compatible inference server.
- **Timeout** — 2.5 seconds on the `urlopen` call.
- **Max tokens** — 6 (enough for a single tier word).
- **Temperature** — 0.0 (deterministic output).

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory contains the executable tool surface. Recent changes include updates to `dom_verify.py` (domain verification) and `rca_ops.py` (root-cause analysis operations). Each module exposes functions that the AI agent can invoke as discrete actions—reading files, executing git commands, verifying DNS/domain state, analyzing failure traces, and managing replay gates and state locks.

### Known Host Targets

The router recognizes these hostnames as signals for CODE-tier routing: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also trigger CODE classification.

## Deployment & Wiring

### Playbooks

The homelab deploys Raphael-related services via Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Port |
|----------|------------|------|
| `deploy_mapper.yml` | `orin-nano` | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — |
| `deploy_ai_master.yml` | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Service port:** `8003`
- **Runtime:** Python virtual environment at `/opt/raphael-mapper/venv`
- **Tasks:** Creates system user, install directory, venv, installs mapper dependencies.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes:

- **Service user:** `maynard` (default, overridable via `ansible_user`)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Target host:** Defaults to `thinkpad-p53`, overridable via `target_worker` variable.

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file. The playbook copies the systemd unit to the appropriate path and manages the service lifecycle.

### Guardrails Summary

The registry enforces guardrails at multiple levels:

- **Routing guardrails** — Tier classification prevents low-complexity prompts from consuming large-model resources and ensures complex architectural work isn't handled by small models.
- **Tool guardrails** — The kanban tool modules provide state locking (`state_lock.py`), replay gating (`replay_gate.py`), and contract operations (`contract_ops.py`) to prevent agents from executing unauthorized or duplicate actions.
- **Deployment guardrails** — Ansible playbooks enforce idempotent, auditable deployments with dedicated system users and isolated virtual environments.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis |
| **DNS** | Domain Name System — the internet's phonebook for resolving domain names to IPs |
| **LLM** | Large Language Model — AI models like GPT or Qwen that generate text |
| **Piper** | A fast, local neural TTS (text-to-speech) engine |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response |
| **TTS** | Text

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:33 AM EST.*
