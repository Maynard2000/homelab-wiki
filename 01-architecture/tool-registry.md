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

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword scan** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. Timeout is 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating to prevent duplicate actions |
| `state_lock.py` | State locking for concurrent safety |
| `architect_ops.py` | Architecture-level planning operations |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Health check and heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic fallback** — `temperature: 0.0` ensures the triage model produces consistent results.
- **Timeout enforcement** — The 2.5-second timeout prevents the router from blocking on a slow or unresponsive inference endpoint.
- **Graceful degradation** — If the LLM fallback fails, the function falls through to keyword-based defaults rather than erroring out.

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple hosts using Ansible playbooks stored in `homelab-iac/`:

| Hostname | Service | Port | Playbook |
|----------|---------|------|----------|
| `orin-nano` | raphael-mapper | 8003 | `deploy_mapper.yml` |
| `thinkpad-p53` | raphael-tts | — | `deploy_raphael_tts_ubuntu.yml` |
| (various) | ai-master | — | `deploy_ai_master.yml` |

### Raphael Mapper (`orin-nano`)

The `deploy_mapper.yml` playbook deploys the AST Repo & Web Contract Mapper:

- **Service user**: `raphael` (system user, no login shell, no home directory)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Runtime**: Python virtual environment at `/opt/raphael-mapper/venv`
- **Privilege escalation**: `become: true` for system-level tasks

### Raphael TTS (`thinkpad-p53`)

The `deploy_raphael_tts_ubuntu.yml` playbook deploys the text-to-speech pipeline:

- **Install directories**: `/opt/raphael-tts` and `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Target host**: Configurable via `target_worker` variable, defaults to `thinkpad-p53`

### AI Master

The `deploy_ai_master.yml` playbook handles systemd unit deployment for the core AI orchestration service. It copies systemd unit files to the target host and manages service lifecycle.

### Network Wiring

The router triage module communicates with the local inference endpoint via HTTP POST to `{ROUTER_URL}/chat/completions`. This endpoint serves the `qwen2.5-3b-instruct` model for fallback classification. The mapper service listens on port 8003. All inter-service communication stays within the homelab network—no external API calls are made for routing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the structure of code, used for static analysis and mapping |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation, often used for AI inference |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:09 AM EST.*
