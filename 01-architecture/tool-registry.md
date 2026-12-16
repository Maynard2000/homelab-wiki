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

### Decision Flow (Layered)

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥ 601 → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `log`, `wiki`, `rag` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no usable token, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads a single config value:

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL of the local inference endpoint |

The system prompt (`TRIAGE_SYSTEM`) is hardcoded and instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agents call post-routing:

| Module | Domain |
|--------|--------|
| `file_ops.py` | File read/write/list operations |
| `git_ops.py` | Git clone, commit, push, status |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Known Host Targets

The triage classifier maintains a list of known hostnames and file extensions used in the short-prompt heuristic: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`, plus extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html`.

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed via `deploy_mapper.yml` to `orin-nano`:

| Setting | Value |
|---------|-------|
| Service name | `raphael-mapper` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | `8003` |
| Runtime | Python venv at `/opt/raphael-mapper/venv` |

The playbook creates the system user, install directory, virtual environment, and installs mapper dependencies.

### Raphael TTS Server & Pipeline

Deployed via `deploy_raphael_tts_ubuntu.yml` to the Ubuntu compute node (default: `thinkpad-p53`):

| Setting | Value |
|---------|-------|
| Install dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| System deps | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system dependencies via apt, sets up the Piper TTS engine, and downloads the ONNX voice model from Hugging Face.

### AI Master Deployment

The `deploy_ai_master.yml` playbook handles systemd unit creation and service registration for the AI master node, ensuring the router and dispatch layer start on boot.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| TTS Server | `thinkpad-p53` | (default Piper) |
| Inference (router) | local | via `ROUTER_URL` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before generating a response, grounding answers in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio, powered here by the Piper engine. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart. |
| **Kanban** | A workflow management method; here it refers to the task-runner framework that executes AI-dispatched tool calls. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **LLM** | Large

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:40 AM EST.*
