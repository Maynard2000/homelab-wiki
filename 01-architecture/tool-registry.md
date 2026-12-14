# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` implements a cascading decision pipeline:

1. **Explicit `@mention` overrides** — The fastest path. `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames, file extensions, or tool targets, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — If all heuristics miss, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for the first matching tier keyword.
6. **Hard fallback** — On any exception or empty response, the function re-checks strategy triggers and defaults to CODE if none match.

The `ROUTER_URL` is imported from `config.py`, keeping the inference endpoint configurable without code changes.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable tool layer:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write/create files on target nodes |
| `git_ops.py` | Clone, commit, push, diff operations |
| `rca_ops.py` | Root-cause analysis data gathering |
| `state_lock.py` | Prevent concurrent tool execution conflicts |

These modules are invoked by the AI agent after routing. The state lock module ensures that only one agent action runs at a time, preventing race conditions on shared infrastructure.

### Guardrails

- **Token cap** — The triage LLM call is capped at 6 tokens, making it impossible for the fallback model to generate verbose output or hallucinate actions.
- **Temperature 0.0** — Deterministic classification; no randomness in routing decisions.
- **Timeout 2.5s** — If the local model doesn't respond in time, the system falls through to the hard-coded keyword fallback rather than blocking.
- **Prompt truncation** — User prompts are capped at 500 characters for the LLM call, preventing context-window abuse.

## Deployment & Wiring

### Service Deployment

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Playbook Structure

Each deployment follows a consistent pattern:

1. **System user creation** — A dedicated `raphael` system user with `/usr/sbin/nologin` shell and no home directory.
2. **Install directory** — Created at `/opt/raphael-<service>` with `0755` permissions owned by the service user.
3. **Python venv** — Isolated virtual environment at `<install_dir>/venv`, created as the service user.
4. **Dependencies** — System packages installed via `apt` (e.g., `ffmpeg`, `yt-dlp`, `espeak-ng` for TTS).
5. **Systemd unit** — Service registered and enabled via `ansible.builtin.copy` to the systemd unit path.

### TTS Pipeline Specifics

The TTS deployment (`deploy_raphael_tts_ubuntu.yml`) targets `thinkpad-p53` by default (configurable via `target_worker` variable). It installs the Piper voice model `en_US-amy-medium` from HuggingFace, stored as base64-encoded URLs in the playbook vars for offline reproducibility.

### Router Integration

The `router_triage.py` module runs as part of the main Raphael application (not as a standalone service). It imports `ROUTER_URL` from `config.py` and makes synchronous HTTP calls to the local inference server. No systemd unit is needed for triage itself—it's invoked in-process by the dispatcher.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **RCA** | Root Cause Analysis — systematic investigation to identify the fundamental cause of a fault |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and classification |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like TTS, RCA, RAG |
| **venv** | Python Virtual Environment — an isolated directory with its own Python packages |
| **systemd** | The init system and service manager on modern Linux distributions |
| **Ansible** | An automation tool for configuration management and application deployment |
| **Tier** | A classification level determining which model or toolchain handles a request |
| **Guardrail** | A constraint that prevents unsafe or unbounded behavior (token caps, timeouts) |
| **Heuristic** | A rule-of-thumb shortcut that avoids expensive computation (keyword matching vs. LLM call) |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:56 AM EST.*
