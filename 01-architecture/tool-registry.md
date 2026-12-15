# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis operations (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), and state locking (`state_lock.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also force STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Configuration

The router reads its inference endpoint from `config.ROUTER_URL`. The triage system prompt (`TRIAGE_SYSTEM`) is a compact instruction that constrains the fallback model to output exactly one word. The JSON payload sent to the inference endpoint uses an OpenAI-compatible `/chat/completions` interface.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` directory houses the executable toolchain. Recent additions include:

- **`trace_ops.py`** — Trace-level operations for distributed request tracking.
- **`rca_ops.py`** — Root-cause analysis operations, invoked when STRATEGY-tier prompts require diagnostic workflows.

These modules are invoked by the AI agent after routing. They operate within the kanban runner's execution context and respect state locks (`state_lock.py`) to prevent concurrent mutations.

### Guardrails

- **State locking** (`state_lock.py`) prevents race conditions when multiple tool invocations touch shared resources.
- **Replay gating** (`replay_gate.py`) ensures idempotent execution—preventing duplicate side effects from retried or replayed requests.
- **Domain verification** (`dom_verify.py`) validates that tool outputs conform to expected schemas before being surfaced to the user.

## Deployment & Wiring

### Service Deployment

Raphael components are deployed via Ansible playbooks targeting specific homelab hosts:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Deploy Playbooks

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user (`raphael`), sets up a Python venv at `/opt/raphael-mapper/venv`, and installs mapper dependencies. Runs as a systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the `en_US-amy-medium` ONNX voice model from HuggingFace, and configures the pipeline at `/opt/raphael-tts`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, managing the core orchestration layer.

### Port & Network Summary

| Component | Port | Protocol |
|-----------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | per `ROUTER_URL` | HTTP (OpenAI-compat) |

All services run under dedicated system users with `/usr/sbin/nologin` shells and are managed via systemd units deployed by Ansible.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **LLM** | Large Language Model — the AI model class used for inference and text generation. |
| **ONNX** | Open Neural Network Exchange — an open format for machine learning models, used here for the Piper TTS voice model. |
| **RAG** | Retrieval-Augmented Generation — a technique where external knowledge is retrieved and injected into prompts. |
| **RCA** | Root-Cause Analysis — systematic diagnosis of the underlying cause of a fault or failure. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. |
| **Triage** | The act of quickly classifying and prioritizing incoming requests (borrowed from medical terminology). |
| **Kanban** | A workflow management method using visual boards; here it refers to the runner that executes tool modules in a structured pipeline. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times—critical for replay safety. |
| **Systemd** | The init system and service manager on Linux; all Raphael services are managed as systemd units. |
| **Venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **OpenAI-compat** | An API interface that mimics OpenAI's `/chat

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:34 PM EST.*
