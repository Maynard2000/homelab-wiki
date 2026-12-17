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

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — Prompts ≤4 words with no known hostnames or file extensions default to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — If still ambiguous, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. A 2.5-second timeout applies.
6. **Final fallback** — On LLM failure or timeout, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The response parser scans the model output for any of these three strings and returns the first match.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory contains the executable tool surface. Recent changes touched `architect_ops.py` and `trace_ops.py`. Each module exposes functions that AI agents call after routing. The full module list:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/edit |
| `git_ops.py` | Git operations |
| `rca_ops.py` | Root-cause analysis |
| `trace_ops.py` | Trace & log inspection |
| `dom_verify.py` | Domain verification |
| `replay_gate.py` | Replay gating |
| `state_lock.py` | State locking |
| `architect_ops.py` | Architecture ops |
| `contract_ops.py` | Contract operations |
| `heartbeat_ops.py` | Heartbeat monitoring |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed on `orin-nano` via `deploy_mapper.yml`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |

The playbook creates the system user, install directory, and a Python virtual environment under the service user.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the target worker (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| User | `maynard` (or `ansible_user`) |
| Raphael dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |

System dependencies installed via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. Voice model ONNX and JSON config files are pulled from Hugging Face (base64-encoded URLs in the playbook).

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation for the core AI master service, copying unit files to the appropriate systemd path.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | `8003` |
| Router Inference | local endpoint | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis and transformation. |
| **RCA** | Root Cause Analysis — systematic process for identifying the fundamental cause of a fault. |
| **LLM** | Large Language Model — a neural network trained on text to generate and understand language. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RAG** | Retrieval-Augmented Generation — combining document retrieval with LLM generation for grounded answers. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible playbook** | A YAML file defining automated tasks and configurations for remote hosts. |
| **Kanban** | A visual workflow management method; here, the task-tracking system driving AI agent work. |
| **Guardrails** | Constraints and validation rules that prevent AI agents from taking unauthorized or unsafe actions. |
| **Triage** | Rapid classification of incoming requests to determine priority and routing path. |
| **Piper** | A fast, local neural TTS system used here for voice synthesis. |
| **`@mention`** | An explicit user tag (e.g., `@32b`) that overrides automatic routing and forces a specific tier. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:10 PM EST.*
