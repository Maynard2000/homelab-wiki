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

The classifier applies rules in strict priority order:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The JSON payload sent to the model is:

```json
{
  "model": "qwen2.5-3b-instruct",
  "messages": [
    {"role": "system", "content": "<TRIAGE_SYSTEM prompt>"},
    {"role": "user", "content": "<prompt truncated to 500 chars>"}
  ],
  "max_tokens": 6,
  "temperature": 0.0
}
```

The system prompt instructs the model to reply with **only one word**: `CHAT`, `CODE`, or `STRATEGY`. The `temperature: 0.0` setting ensures deterministic classification.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/list operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain name verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Health/heartbeat checks |

### Known Host Targets

The triage classifier maintains a list of known hostnames and file extensions used to distinguish meaningful short prompts from casual chat: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, plus extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via the `deploy_mapper.yml` Ansible playbook to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates a system user, sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and installs mapper dependencies.

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via `apt`: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. The voice model ONNX and JSON config files are fetched from Hugging Face (URLs base64-encoded in the playbook).

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the core AI master process, ensuring the router triage endpoint is available at boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root-Cause Analysis — systematic process for identifying the fundamental reason for a fault. |
| **LLM** | Large Language Model — a neural network trained on text to generate and understand language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **Kanban** | A workflow management method using visual boards to track work items through stages. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible** | An automation tool for configuring, provisioning, and deploying software across servers. |
| **Triage** | The process of quickly classifying and prioritizing incoming requests for routing. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:30 PM EST.*
