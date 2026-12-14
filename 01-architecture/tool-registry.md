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

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `rag`, `wiki`, or `log` route to CODE.
5. **LLM fallback** — For anything still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing usable, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` package exposes discrete capabilities as importable Python modules:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create on target hosts |
| `git_ops.py` | Git clone, pull, commit, push operations |
| `rca_ops.py` | Root-cause analysis data gathering & reporting |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay gating to prevent duplicate task execution |
| `state_lock.py` | State locking to serialize concurrent operations |

These modules are invoked by the AI agent runtime after triage has selected the appropriate tier and model. The `__init__.py` exposes them as a unified tool surface.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael's supporting services are deployed across the homelab using dedicated Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via `deploy_mapper.yml`:

- **System user**: `raphael` (nologin, no home)
- **Install directory**: `/opt/raphael-mapper` (mode `0755`)
- **Python venv**: Created at `/opt/raphael-mapper/venv`
- **Service port**: `8003`
- **Service name**: `raphael-mapper`

### Raphael TTS Pipeline

Deployed on `thinkpad-p53` via `deploy_raphael_tts_ubuntu.yml`:

- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice model**: `en_US-amy-medium` (Piper TTS)
- **Piper directory**: `/opt/piper`
- **Raphael directory**: `/opt/raphael-tts`
- **User**: `maynard` (default)

### AI Master Service

The `deploy_ai_master.yml` playbook installs the AI Master as a **systemd unit**, ensuring it starts on boot and restarts on failure. The systemd unit file is copied to the target host's systemd directory.

### Router Triage Wiring

The triage module reads `ROUTER_URL` from `config.py` and communicates with the local inference endpoint over HTTP. No reverse proxy or additional middleware is required—the triage call is a direct `urllib.request` POST to `/chat/completions` with a 2.5-second timeout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **Piper** | A fast, local neural TTS engine optimized for edge devices |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language |
| **systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart |
| **Ansible** | An automation tool that deploys and configures systems using YAML playbooks over SSH |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages |
| **CHAT tier** | The simplest routing tier for conversational, no-tool prompts handled by a small/fast model |
| **CODE tier** | Mid-complexity routing for single-file operations, tool lookups, and status checks |
| **STRATEGY tier** | High-complexity routing for architecture decisions, multi-file surgery, and system planning |
| **Replay gating** | A mechanism preventing the same task from being executed twice, ensuring idempotency |
| **State locking** | A concurrency control mechanism ensuring only one

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:26 PM EST.*
