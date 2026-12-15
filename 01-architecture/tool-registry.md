# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

### Triage Decision Flow

The `classify_tier()` function follows a strict waterfall:

1. **Explicit `@mention` override** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

Key design choices:
- **Prompt truncation** — Only the first 500 characters of the user prompt are sent to the fallback model, keeping token usage minimal.
- **Zero temperature** — Ensures deterministic classification on every run.
- **2.5-second timeout** — Prevents triage from becoming a bottleneck if the inference server is under load.

### Kanban Tool Modules

These modules live under `ee-kanban-runner/app/tools/` and are invoked by AI agents after routing:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Git clone, pull, commit, and diff operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay protection and idempotency gating |
| `state_lock.py` | State locking to prevent concurrent mutations |

### Deployment Playbooks

The registry's supporting services are deployed via Ansible playbooks from the `homelab-iac` repository:

| Playbook | Target Host | Service | Port |
|----------|-------------|---------|------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper | 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts | — |
| `deploy_ai_master.yml` | (varies) | ai-master | — |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) runs on `orin-nano` under a dedicated system user `raphael` with `/usr/sbin/nologin` shell. It installs to `/opt/raphael-mapper` with its own Python virtual environment.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installing dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model `en_US-amy-medium`. It runs under the `maynard` user at `/opt/raphael-tts` with a separate `/opt/piper` directory for the voice engine.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Inference (triage) | local | via `ROUTER_URL` |

### Systemd & Service Management

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies systemd unit files to the target host. The `deploy_mapper.yml` playbook creates the service user, install directory, and Python venv before deploying the application.

### Ansible Playbook Patterns

All deployment playbooks follow a consistent pattern:
- **`become: true`** — Privilege escalation for system-level tasks.
- **Idempotent venv creation** — Uses `creates:` guard to skip if venv already exists.
- **Variable-driven targets** — Hosts are parameterized (e.g., `target_worker | default('thinkpad-p53')`) for flexible deployment.
- **Base64-encoded URLs** — The TTS playbook uses base64-encoded Hugging Face URLs for voice model downloads, avoiding plaintext URL exposure in playbook output.

### Guardrails Summary

The registry enforces guardrails at multiple levels:
- **Routing guardrails** — Tier classification prevents low-complexity prompts from consuming expensive 32B/35B model resources.
- **Tool guardrails** — `replay_gate.py` and `state_lock.py` prevent duplicate executions and concurrent state mutations.
- **Deployment guardrails** — Ansible playbooks use idempotent tasks, dedicated service accounts, and isolated virtual environments to maintain host integrity.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses. |
| **GPU** | Graphics Processing Unit — a specialized processor used for AI inference acceleration. |
| **JSON** | JavaScript Object Notation — a lightweight

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:46 PM EST.*
