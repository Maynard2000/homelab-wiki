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

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is sent to the local `qwen2.5-3b-instruct` endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6`, `temperature: 0.0`, and a system prompt instructing single-word classification. Timeout is 2.5 seconds.
6. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports its inference endpoint from `config.py` via `ROUTER_URL`. Key parameters baked into the LLM fallback call:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `model` | `qwen2.5-3b-instruct` | Lightweight classifier |
| `max_tokens` | `6` | Single-word output only |
| `temperature` | `0.0` | Deterministic classification |
| `timeout` | `2.5s` | Latency guard on edge HW |
| `prompt truncation` | `p[:500]` | Caps input to 500 chars |

### Kanban Tool Modules

These modules live under `ee-kanban-runner/app/tools/` and are invoked by AI agents post-routing:

- **`file_ops.py`** — Read, write, and manipulate files on target hosts.
- **`git_ops.py`** — Clone, commit, push, and manage repositories.
- **`rca_ops.py`** — Root-cause analysis workflows for incident diagnosis.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Prevents duplicate or replayed actions.
- **`state_lock.py`** — Ensures exclusive state access during multi-step operations.

### Known Host Targets

The triage classifier recognizes these hostnames and file extensions as signals that a prompt is operational (CODE/STRATEGY) rather than conversational:

`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, plus extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed to `orin-nano` via the `deploy_mapper.yml` Ansible playbook:

| Setting | Value |
|---------|-------|
| Host | `orin-nano` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Service port | `8003` |
| Python env | venv at `/opt/raphael-mapper/venv` |

The playbook creates a dedicated system user, sets up a Python virtual environment, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable Ubuntu compute node (defaults to `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Host | `thinkpad-p53` (default) |
| User | `maynard` (or `ansible_user`) |
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. Voice model ONNX weights and JSON config are fetched from HuggingFace via base64-encoded URLs.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the primary AI orchestration node, ensuring the router triage endpoint is available at boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with fetched context from external knowledge sources. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models. |
| **LLM** | Large Language Model — a neural network trained on text to generate and classify language. |
| **HW** | Hardware — physical computing components (CPU, RAM, GPU, etc.). |
| **DNS** | Domain Name System — the service translating domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages daemons, boot processes, and unit files. |
| **Kanban** | A workflow management method; here refers to the task runner that executes AI-dispatched tool actions

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:53 PM EST.*
