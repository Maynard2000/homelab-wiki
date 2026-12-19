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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `log`, `search`, `rag`, `wiki` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the strategy triggers are re-checked; anything remaining defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single configuration value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of local inference endpoint |

The LLM fallback payload is hardcoded: model `qwen2.5-3b-instruct`, `max_tokens: 6`, `temperature: 0.0`. This ensures deterministic, single-word classification with minimal compute.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module invoked by the AI agent after routing. Key modules include:

| Module | Function |
|--------|----------|
| `file_ops.py` | Read, write, list files on target hosts |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace collection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture diagram & plan ops |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node health heartbeat checks |

### Known Host Targets

The triage system recognizes these hostnames as indicators that a prompt is infrastructure-related (not casual chat): `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also trigger non-CHAT classification.

## Deployment & Wiring

### Deploy Playbooks

Raphael services are deployed via Ansible playbooks targeting specific nodes:

| Playbook | Target Host | Port | Service Name |
|----------|-------------|------|--------------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | raphael-mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — | raphael-tts |
| `deploy_ai_master.yml` | ai-master | — | ai-master |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Steps:** Creates system user → creates install dir → sets up Python venv → installs mapper dependencies → deploys systemd unit.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user`)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice assets:** Downloaded from HuggingFace (base64-encoded URLs in playbook vars)

### AI Master Deployment (`deploy_ai_master.yml`)

Deploys the core AI master service with a systemd unit file copied to the target host. This is the primary inference endpoint that the router triage system communicates with via `ROUTER_URL`.

### Systemd Integration

All Raphael services run as systemd-managed processes under dedicated system users. The deploy playbooks use `ansible.builtin.copy` to install unit files, ensuring services survive reboots and can be monitored via `systemctl status`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved context (documents, wiki pages) alongside the user's prompt to improve accuracy. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:53 AM EST.*
