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

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE scan** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is sent to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.
6. **Hard fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local OpenAI-compatible inference endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay protection and idempotency gating |
| `state_lock.py` | Prevent concurrent conflicting operations |

### Deployment Targets

The Raphael ecosystem deploys across multiple nodes via Ansible playbooks:

| Host | Role | Port |
|------|------|------|
| `orin-nano` | AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | TTS Server & Pipeline | — |

The mapper service (`raphael-mapper`) runs as a dedicated system user (`raphael`) with a Python virtual environment at `/opt/raphael-mapper`. The TTS pipeline (`raphael-tts`) installs at `/opt/raphael-tts` with Piper voice models at `/opt/piper`, using the `en_US-amy-medium` voice.

## Deployment & Wiring

### Ansible Playbooks

**`deploy_mapper.yml`** targets `orin-nano` and:
- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python venv.
- Installs mapper dependencies and configures the service on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** targets `thinkpad-p53` (configurable via `target_worker` variable) and:
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Downloads Piper voice models (ONNX + JSON) from HuggingFace.
- Sets up the TTS pipeline under `/opt/raphael-tts`.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation via `ansible.builtin.copy`.

### Service User & Permissions

All Raphael services run under dedicated system users with no login shell. The mapper uses `raphael` as both owner and group with `0755` directory permissions. The TTS service uses the `ansible_user` (defaulting to `maynard`) for ownership.

### Port Assignments

| Service | Port |
|---------|------|
| Raphael AST Mapper | 8003 |
| Router Triage (inference) | Configured via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault or failure |
| **LLM** | Large Language Model — AI models trained on massive text corpora to generate and reason about language |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **RAG** | Retrieval-Augmented Generation — technique where relevant documents are fetched and injected into a prompt to ground model responses |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format used for API payloads |
| **DNS** | Domain Name System — the internet's directory service translating domain names to IP addresses |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts between projects |
| **systemd** | The default init system and service manager on most Linux distributions, responsible for starting and monitoring daemons |
| **Ansible** | An automation tool for configuring, deploying, and orchestrating software across multiple machines using YAML playbooks |
| **Kanban** | A visual workflow management method; here refers to the task-runner framework that executes AI-dispatched operations |
| **Idempotency** | The property of an operation producing the same result whether run once or multiple times — critical for replay-safe automation |
| **Triage** | Originally

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:40 PM EST.*
