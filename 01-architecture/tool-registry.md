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

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag`, and `inventory` route to CODE.
5. **Local model fallback** — For anything still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies.
6. **Final fallback** — If the model call fails or returns an unrecognised response, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` serves a discrete operational domain:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files on target hosts |
| `git_ops.py` | Clone, commit, push, and branch operations |
| `rca_ops.py` | Root-cause analysis and diagnostic workflows |
| `dom_verify.py` | Domain and DNS verification checks |
| `replay_gate.py` | Replay protection and idempotency gating |
| `state_lock.py` | State locking to prevent concurrent mutations |

### Key Configuration Values

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint serving `qwen2.5-3b-instruct`.
- **`TRIAGE_SYSTEM`** — The system prompt embedded in `router_triage.py` that instructs the fallback model to reply with exactly one word: CHAT, CODE, or STRATEGY.
- **Known targets list** — Hostnames (`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`) and file extensions (`.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) used to distinguish substantive short prompts from casual chat.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install directory | `/opt/raphael-mapper` |
| Port | `8003` |
| Runtime | Python venv at `/opt/raphael-mapper/venv` |

The playbook creates the system user, install directory, and virtual environment, then installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install directory | `/opt/raphael-tts` |
| Piper directory | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System deps | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system dependencies via `apt`, sets up the Piper TTS engine, and downloads the ONNX voice model and its JSON config from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook provisions the AI master node with a systemd unit for the core Raphael service, ensuring the router and dispatch layer start on boot and restart on failure.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| TTS Server | `thinkpad-p53` | varies |
| AI Master | ai-master | systemd-managed |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **AST** | Abstract Syntax Tree — a tree-structured representation of code used for analysis and mapping. |
| **RCA** | Root Cause Analysis — the process of identifying the underlying cause of a fault or failure. |
| **DNS** | Domain Name System — the internet's directory service translating domain names to IP addresses. |
| **Idempotency** | The property of an operation producing the same result whether run once or multiple times — critical for replay-safe automation. |
| **Kanban** | A visual workflow management method; here it refers to the task-tracking system that queues and dispatches AI tool invocations. |
| **Systemd** | The init system and service manager on Linux; it controls how daemons start, stop, and restart. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:48 PM EST.*
