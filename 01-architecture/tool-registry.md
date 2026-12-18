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

The classifier in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — Prompts ≤4 words with no known host or file-extension targets default to CHAT.
4. **Tool-trigger CODE gate** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — On any exception, the classifier re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports a single config value:

- **`ROUTER_URL`** — The base URL of the local OpenAI-compatible inference endpoint (e.g., Ollama or vLLM). All fallback classification calls hit `{ROUTER_URL}/chat/completions`.

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff repositories |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Distributed trace inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Prevent concurrent state mutations |
| `architect_ops.py` | High-level architecture planning |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node health/heartbeat monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Timeout enforcement** — The fallback LLM call has a hard 2.5-second timeout; failure falls through to the deterministic keyword fallback.
- **Deterministic floor** — Even if the LLM is unreachable, the keyword cascade guarantees a valid tier assignment.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default Piper) |

### Ansible Playbooks

Three key playbooks manage deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper` with a Python venv, and configures a systemd service (`raphael-mapper`) on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and the Piper voice model (`en_US-amy-medium`) under `/opt/raphael-tts` and `/opt/piper`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with its systemd unit file.

### Systemd Integration

Each deployed service runs as a dedicated systemd unit under a non-privileged system user (`raphael` with `/usr/sbin/nologin` shell). The playbooks use `ansible.builtin.copy` to install unit files and `systemd` module tasks to enable and start services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with retrieved context from a knowledge base |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for static analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **LLM** | Large Language Model — a neural network trained on text to generate/understand language |
| **JSON** | JavaScript Object Notation — a lightweight text format for structured data exchange |
| **DNS** | Domain Name System — the internet's phonebook mapping domain names to IP addresses |
| **RCA** | Root-Cause Analysis — systematic investigation to identify the fundamental cause of a fault |
| **TLC** | (not used here) |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like RCA, DNS, TTS |
| **Kanban** | A visual workflow management method; here it refers to the task-runner framework that executes AI tool calls |
| **systemd** | The init system and service manager on Linux; manages daemons, their startup, and lifecycle |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages, avoiding dependency conflicts |
| **Piper** | A fast, local neural TTS engine

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:01 PM EST.*
