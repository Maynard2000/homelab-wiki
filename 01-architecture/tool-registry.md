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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function evaluates in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known target identifiers (hostnames, file extensions), it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction block that constrains the fallback model to output exactly one word. Key parameters:

- **Model**: `qwen2.5-3b-instruct` (local, low-latency)
- **Max tokens**: 6 (just enough for one tier word)
- **Temperature**: 0.0 (deterministic)
- **Timeout**: 2.5 seconds
- **Prompt truncation**: 500 characters sent to the fallback model

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution. These modules handle the actual work—reading/writing files, running git commands, performing root-cause analysis, verifying domains, gating replays, locking state, and managing heartbeats.

### Deployment Targets

The Raphael ecosystem deploys across multiple nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

- **Service user**: `raphael` (system user, no login shell)
- **Install directory**: `/opt/raphael-mapper`
- **Service port**: `8003`
- **Steps**: Creates system user → creates install dir → sets up Python venv → installs mapper dependencies → deploys systemd unit.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

- **Service user**: `maynard` (or `ansible_user`)
- **Install directories**: `/opt/raphael-tts`, `/opt/piper`
- **Voice model**: `en_US-amy-medium` (Piper TTS)
- **System dependencies**: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **Voice assets**: Downloaded from HuggingFace (base64-encoded URLs for the ONNX model and JSON config).

### AI Master

Deployed via `deploy_ai_master.yml` with a systemd unit file copied to the target host. The playbook manages the full lifecycle of the AI Master service.

### Router Triage Wiring

The router itself is a Python module imported by the dispatch layer. It requires:

- `config.py` with `ROUTER_URL` pointing to the local inference endpoint (e.g., an Ollama or vLLM server).
- No systemd unit of its own—it runs in-process within the Raphael dispatch pipeline.
- Network access to the inference endpoint on the local network.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and mapping. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground AI responses. |
| **LLM** | Large Language Model — a neural network trained on text to generate and understand language. |
| **systemd** | The init system and service manager on Linux; manages how daemons start/stop. |
| **Ansible** | An automation tool for configuring and deploying software across servers. |
| **venv** | Python virtual environment — an isolated directory for Python packages. |
| **Kanban** | A visual task management system; here refers to the task runner framework. |
| **Guardrails** | Constraints and rules that prevent AI agents from taking unauthorized actions. |
| **Dispatch** | The act of routing an

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:27 AM EST.*
