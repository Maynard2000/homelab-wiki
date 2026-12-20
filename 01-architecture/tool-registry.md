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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — Prompts of ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The model replies with a single tier word.
6. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers; otherwise it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word. The prompt is truncated to 500 characters before sending to keep inference fast.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Commit, push, branch ops |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace/log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating logic |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture ops |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat/health |

### Guardrails

- **Single-tier enforcement** — Every prompt resolves to exactly one tier; no multi-tier fan-out.
- **Timeout ceiling** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic overrides** — `@mention` tags and keyword triggers are evaluated before any model call, ensuring predictable routing for common patterns.
- **Default-to-CODE** — If all heuristics and the LLM fail, the system defaults to CODE rather than STRATEGY, keeping the blast radius small.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Three key playbooks manage deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as a systemd service named `raphael-mapper`.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on a configurable worker (defaults to `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under its own systemd unit. The mapper service (`raphael-mapper`) runs as the `raphael` system user on port 8003. The TTS pipeline runs under the deploying user (default `maynard`). Both use Ansible's `ansible.builtin.copy` to install unit files and `systemd` to manage lifecycle.

### Inference Endpoint

The router triage module communicates with the local LLM inference server via the `ROUTER_URL` environment variable, hitting the `/chat/completions` endpoint with a standard OpenAI-compatible JSON payload. This keeps the triage path dependency-free—only `urllib.request` and `json` from the standard library.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis to identify the fundamental cause of a fault. |
| **LLM** | Large Language Model — an AI model trained on large text corpora to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before generating a response. |
| **Venv** | Python Virtual Environment — an isolated directory with its own Python packages, avoiding system-wide conflicts. |
| **Systemd** | The init system and service manager on most Linux distributions; manages how services start, stop, and restart. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across servers. |
| **Kanban** | A visual task management method; here

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:18 PM EST.*
