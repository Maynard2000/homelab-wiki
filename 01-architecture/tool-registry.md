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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ reasoning model |

### Routing Decision Flow

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known target identifiers (hostnames, file extensions), it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Commit, diff, branch ops |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace capture/replay |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architect operations |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat/health ops |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request`.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic fallback** — If the LLM is unreachable, the function falls back to keyword matching and defaults to CODE (the safest middle tier).
- **Prompt truncation** — Only the first 500 characters of the prompt are sent to the fallback model, keeping token usage minimal.

## Deployment & Wiring

### Deploy Playbooks

The homelab uses Ansible playbooks to deploy Raphael services across nodes:

| Playbook | Target Host | Service | Port |
|----------|------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- Creates a Python virtual environment and installs mapper dependencies.

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default: `thinkpad-p53`):

- **Install directory**: `/opt/raphael-tts`
- **Piper directory**: `/opt/piper`
- **Voice model**: `en_US-amy-medium` (downloaded via base64-encoded HuggingFace URLs)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### Systemd Integration

Services are managed via systemd units deployed by the playbooks. The `deploy_ai_master.yml` playbook copies systemd unit files to the target host, ensuring services start on boot and can be managed with standard `systemctl` commands.

### Network Wiring

The router triage module communicates with the local inference endpoint via `ROUTER_URL` (configured in `config.py`). The mapper service listens on port `8003`. All inter-service communication stays within the homelab network—no external API calls are made for routing or triage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **CHAT** | Routing tier for simple conversational prompts; handled by the smallest model |
| **CODE** | Routing tier for single-file scripts, tool lookups, and operational commands |
| **STRATEGY** | Routing tier for architecture, multi-file changes, and system-level planning |
| **LLM** | Large Language Model — the AI model that generates responses |
| **RCA** | Root-Cause Analysis — systematic diagnosis of why something failed |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context before generating a response |
| **AST Mapper** | Service that maps code structure across the repository for navigation |
| **Kanban** | Task management system; here refers to the

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:02 PM EST.*
