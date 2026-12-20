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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "restart" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The system prompt embedded in `TRIAGE_SYSTEM` instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files |
| `git_ops.py` | Git operations (commit, push, diff) |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain verification checks |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Health and heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Deterministic fallback** — `temperature: 0.0` ensures the triage model produces reproducible classifications.
- **Timeout enforcement** — The 2.5-second timeout prevents triage from blocking the pipeline if the inference endpoint is slow or unavailable.
- **Default-to-CODE** — If all else fails, the system routes to CODE rather than STRATEGY, keeping the heavier model reserved for genuinely complex requests.

## Deployment & Wiring

### Ansible Playbooks

The Raphael ecosystem is deployed via dedicated Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Service port:** `8003`
- Creates a Python virtual environment under the install directory and installs mapper dependencies.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`):

- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from Hugging Face)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file. The playbook copies the systemd unit to the appropriate path and enables the service.

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook explicitly copies a systemd unit file, ensuring the AI Master service starts on boot and can be monitored via standard `systemctl` commands.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **CHAT** | The simplest routing tier for greetings, acknowledgments, and conversational replies. Handled by a small 3B-parameter model. |
| **CODE** | The middle routing tier for single-file scripts, tool lookups, git operations, and status checks. Handled by a 14B-class model. |
| **STRATEGY** | The heaviest routing tier for architecture decisions, multi-file surgery, Ansible playbooks, and root-cause diagnosis. Handled by 32B+ models. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:05 PM EST.*
