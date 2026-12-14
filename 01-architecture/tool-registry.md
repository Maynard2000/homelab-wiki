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

The `classify_tier()` function follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompts ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "log", "restart" route to CODE.
5. **LLM fallback** — A JSON payload is sent to the local `qwen2.5-3b-instruct` endpoint (via `ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the [LLM](/glossary#llm) call fails, strategy triggers are re-checked; otherwise the default is CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrent state locking |

### Deployed Raphael Services

The homelab runs several Raphael-branded services deployed via Ansible playbooks:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper (`raphael-mapper`) | `orin-nano` | 8003 |
| Raphael TTS (`raphael-tts`) | `thinkpad-p53` | — |
| AI Master (`deploy_ai_master.yml`) | Various | — |

## Deployment & Wiring

### Raphael AST Repo & Web Contract Mapper

Deployed to `orin-nano` via `deploy_mapper.yml`:

- **Service user:** `raphael` (system account, `/usr/sbin/nologin`, no home)
- **Install directory:** `/opt/raphael-mapper`
- **Service port:** `8003`
- **Runtime:** Python virtual environment at `/opt/raphael-mapper/venv`
- **Tasks:** Creates system user → creates install dir → provisions venv → installs Python dependencies → deploys systemd unit

### Raphael TTS Server

Deployed via `deploy_raphael_tts_ubuntu.yml` to a configurable worker node (default: `thinkpad-p53`):

- **Raphael directory:** `/opt/raphael-tts`
- **Piper directory:** `/opt/piper`
- **Voice model:** `en_US-amy-medium` (ONNX format, downloaded from HuggingFace)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- **User:** Defaults to `ansible_user` or `maynard`

### AI Master Deployment

The `deploy_ai_master.yml` playbook provisions the AI Master service with a systemd unit file, handling the core inference orchestration layer.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router Triage (inference) | Via `ROUTER_URL` | HTTP |

All services run under systemd, managed by Ansible playbooks in the `homelab-iac` repository. The `become: true` directive ensures root-level installation for system users, directories, and service units.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **LLM** | Large Language Model — a neural network trained on text for generation tasks |
| **RCA** | Root Cause Analysis — systematic process for identifying the origin of faults |
| **RAG** | Retrieval-Augmented Generation — combining search/retrieval with LLM generation |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **HTTP** | HyperText Transfer Protocol — foundation of data communication on the web |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation |
| **RAM** | Random Access Memory — volatile working memory in a computer |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **Pi-hole** | Network-level ad blocker acting as a DNS sinkhole |
| **systemd** | The default init system and service manager on modern Linux |
| **Ansible** | An automation tool for configuration management and application deployment |
| **venv** | Python virtual environment — an isolated Python installation for a project |
| **Kanban** | A visual workflow management method; here refers to the task runner framework |
| **Triage** | Classification/prioritization of incoming requests to

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:28 PM EST.*
