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

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or any prompt ≥601 characters forces STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately escalate to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local OpenAI-compatible endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool surface. Recent changes include:

- **`architect_ops.py`** — Architect-level operations for multi-file surgery and system design tasks.
- **`dom_verify.py`** — Domain verification tool for checking DNS/SSL state across homelab services.
- **`html_assembler.py`** — HTML assembly utility for generating structured output pages.

These modules are invoked by the AI agent after routing. Each module exposes discrete functions that the agent can call as tool actions, forming the bridge between classified intent and actual execution.

### Guardrails

- **Single-tier enforcement** — Every prompt resolves to exactly one tier; no cascading or multi-tier dispatch.
- **Timeout ceiling** — The LLM fallback uses a 2.5-second timeout, preventing triage from becoming a bottleneck.
- **Deterministic fallback** — If the LLM is unreachable, the system falls back to keyword matching rather than blocking or erroring.
- **State locking** (`state_lock.py`) — Prevents concurrent tool execution conflicts during kanban card processing.
- **Replay gating** (`replay_gate.py`) — Ensures tool actions are not re-executed on retry, maintaining idempotency.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed across multiple homelab nodes using dedicated Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Install directory:** `/opt/raphael-mapper`
- **Port:** `8003`
- **Runtime:** Python virtual environment at `/opt/raphael-mapper/venv`
- **Service name:** `raphael-mapper` (systemd unit)

The playbook creates the system user, install directory, virtual environment, and installs Python dependencies. The service runs as a systemd unit under the `raphael` user.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user`)
- **Install directories:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

The TTS pipeline uses Piper for neural speech synthesis with the Amy medium voice model, downloaded from Hugging Face.

### AI Master Deployment (`deploy_ai_master.yml`)

Deploys the core AI master service as a systemd unit. The playbook copies the systemd unit file to the appropriate path and enables the service.

### Router Triage Configuration

The router triage module reads `ROUTER_URL` from `config.py`, pointing to the local OpenAI-compatible inference endpoint. No external API keys or cloud dependencies are required—everything runs on-premises.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **LLM** | Large Language Model — AI models trained on massive text corpora for generation tasks |
| **DNS** | Domain Name System — the internet's phonebook mapping domain names to IPs |
| **SSL** | Secure Sockets Layer — cryptographic protocol for encrypted network communication |
| **RAM** | Random Access Memory — volatile working memory in a computer |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute tasks |
| **RAG** | Retrieval-Augmented Generation — pattern where AI fetches relevant docs before answering |
| **RCA** | Root Cause Analysis — systematic process for identifying fault origins |
| **IaC** | Infrastructure as

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:05 AM EST.*
