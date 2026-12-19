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

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately escalate to STRATEGY.
3. **Short-message CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool-trigger CODE heuristic** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no usable result, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction block that constrains the fallback model to output exactly one word. The prompt is truncated to 500 characters before submission to keep token usage minimal.

Key configuration points:

- **Endpoint**: `ROUTER_URL` (set in `config.py`) — points to the local OpenAI-compatible inference server.
- **Model**: `qwen2.5-3b-instruct` — chosen for speed and low resource footprint.
- **Timeout**: 2.5 seconds — hard limit on the fallback LLM call.
- **Temperature**: 0.0 — deterministic classification, no randomness.
- **Max tokens**: 6 — only enough for a single tier word.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. These modules handle the actual work—reading/writing files, running git commands, performing root-cause analysis, verifying domains, gating replays, locking state, and managing heartbeats. The registry ensures the right agent (matched to the tier) has access to the right tools.

### Deployment Targets

The Raphael ecosystem deploys across multiple nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Ansible Playbooks

Deployment is fully automated through Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user (`raphael`), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as service `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `python3`, `espeak-ng`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, managing the core orchestration layer.

### Systemd Integration

Services are managed as systemd units. The AI Master playbook copies a unit file to the system's systemd directory. The Raphael Mapper runs under the `raphael` system user with `/usr/sbin/nologin` shell and no home directory—standard hardening for service accounts.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Inference | (from `ROUTER_URL`) | HTTP |

The router triage itself is not a standalone service—it's a Python module imported by the dispatch layer, making it zero-overhead at runtime.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **RCA** | Root Cause Analysis — a method of problem decomposition to identify the fundamental reason for a fault. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **LLM** | Large Language Model — the AI model class powering text generation and classification. |
| **Triage** | Borrowed from medical terminology: rapid classification of incoming requests to determine priority and routing. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **systemd** | The init system and service manager on modern Linux distributions; manages daemons, their lifecycle, and dependencies. |
| **venv** | Python virtual environment — an isolated

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:42 AM EST.*
