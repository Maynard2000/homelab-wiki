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

### Decision Cascade (router_triage.py)

The classifier evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `search`, `rag`, `wiki` force CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for the first matching tier word.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word. No external config files or environment variables are needed beyond the endpoint URL.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file. The registry dispatches to the correct module based on the routed tier and the specific operation requested. Key modules include:

- **`file_ops.py`** — Read, write, list, and diff files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and branch management.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace collection and inspection.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay protection and idempotency gating.
- **`state_lock.py`** — Distributed state locking to prevent concurrent mutations.
- **`architect_ops.py`** — High-level architecture planning and multi-file surgery.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Service health and heartbeat monitoring.

## Deployment & Wiring

### Ports & Service Mapping

The Raphael ecosystem deploys across multiple hosts via Ansible playbooks. Key services and their ports:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` (default) | — |

### Ansible Playbooks

Three primary playbooks govern deployment:

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as a systemd service named `raphael-mapper` on port 8003.

**`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to a configurable worker node (defaults to `thinkpad-p53`):
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with the `en_US-amy-medium` voice model.
- Installs to `/opt/raphael-tts` with Piper at `/opt/piper`.
- Uses `maynard` as the default Ansible user.

**`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file copied to the target host.

### Systemd Integration

All Raphael services run as systemd units managed by Ansible. The `deploy_ai_master.yml` playbook copies the unit file directly to the target. The mapper service runs under the dedicated `raphael` system user with no login shell, following least-privilege conventions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook that translates domain names to IP addresses. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or failure. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **TTS** | Text-to-Speech — technology that converts written text into spoken audio. |
| **Triage** | The act of quickly classifying and prioritizing incoming requests to route them to the right handler. |
| **Idempotency** | The property of an operation that can be applied multiple times without changing the result beyond the first application. |
| **Systemd** | The init system and service manager on

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:54 PM EST.*
