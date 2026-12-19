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

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **Local model fallback** — A JSON payload is POSTed to the `ROUTER_URL` endpoint using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword. Timeout is capped at 2.5 seconds.
6. **Final fallback** — If the model call fails or returns nothing parseable, a second strategy-keyword check runs; otherwise the default is CODE.

## Configuration & Components

### Router Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction block that constrains the fallback model to output exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing operations the AI agents call post-routing:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/create |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace capture & replay |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture planning |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat |

### Guardrails

- **No external HTTP dependencies** in triage—only `urllib.request` to the local endpoint.
- **Deterministic fallback** — `temperature: 0.0` ensures reproducible tier classification.
- **Timeout enforcement** — 2.5-second hard cap on model inference prevents blocking.
- **Default-to-CODE** — If all else fails, the system defaults to CODE rather than STRATEGY, keeping resource usage conservative.

## Deployment & Wiring

### Playbooks

The homelab deploys Raphael services via Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Port |
|----------|-------------|------|
| `deploy_mapper.yml` | `orin-nano` | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | — |
| `deploy_ai_master.yml` | (master node) | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user**: `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Python venv**: Created at `/opt/raphael-mapper/venv` under the `raphael` user
- **Tasks**: Ensures system user exists → creates install directory → creates venv → installs mapper dependencies

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`):

- **User**: `maynard` (or `ansible_user` override)
- **Directories**: `/opt/raphael-tts` (TTS), `/opt/piper` (Piper engine)
- **Voice model**: `en_US-amy-medium` (ONNX format, downloaded from HuggingFace)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### deploy_ai_master.yml

Deploys the AI master service with a systemd unit file copied to the target node's systemd directory.

### Systemd Integration

Services run as systemd units under dedicated system users. The `deploy_ai_master.yml` playbook copies unit files directly to the Ansible-factured systemd path. Each service runs under `become: true` with a non-privileged system account.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **RCA** | Root-Cause Analysis — systematic identification of a fault's origin |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before AI inference |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **HTTP** | HyperText Transfer Protocol — foundation of data communication on the web |
| **URL** | Uniform Resource Locator — address of a resource on a network |
| **venv** | Virtual Environment — an isolated Python environment with its own packages |
| **systemd** | Linux

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:49 PM EST.*
