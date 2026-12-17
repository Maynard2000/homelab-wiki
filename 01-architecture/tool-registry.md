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

## Configuration & Components

### Router Triage Decision Cascade

`router_triage.py` evaluates prompts through a strict priority waterfall:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known target hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — The remaining ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The system prompt instructs the model to reply with exactly one word.
7. **Final fallback** — If the LLM call fails or returns an unparseable response, the function re-checks strategy triggers one last time; anything unmatched defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, patch files on target hosts |
| `git_ops.py` | Clone, commit, push, diff repositories |
| `rca_ops.py` | Root-cause analysis and log correlation |
| `trace_ops.py` | Distributed trace capture and replay |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating and validation |
| `state_lock.py` | Distributed state locking for concurrent tasks |
| `architect_ops.py` | High-level architecture planning actions |
| `contract_ops.py` | Service contract validation |
| `heartbeat_ops.py` | Node heartbeat and liveness probes |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local OpenAI-compatible inference endpoint.
- **`TRIAGE_SYSTEM`** — The system prompt embedded in `router_triage.py` that constrains the fallback model to single-word tier classification.
- **Tool module imports** — Agents discover and invoke tools by module path under `ee-kanban-runner/app/tools/`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Three primary playbooks govern deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as a systemd service on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline to a configurable worker (default: `thinkpad-p53`). Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and Python tooling. Downloads the `en_US-amy-medium` ONNX voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the core AI master service with a systemd unit file, handling the main orchestration layer.

### Systemd Integration

All Raphael services run as systemd units under a dedicated `raphael` system user (nologin shell, no home directory). The Ansible playbooks copy unit files into the standard systemd path and enable them for automatic startup on boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **RCA** | Root-Cause Analysis — systematically identifying the underlying cause of a fault or failure. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on modern Linux; handles starting, stopping, and monitoring services. |
| **Kanban** | A visual task-management workflow; here it refers to the task runner that executes AI-driven operations. |
| **Tier** | A routing classification level (CHAT/CODE/STRATEGY) determining which model handles a request. |
| **Guardrails** | Safety constraints and validation rules that prevent tools from executing unauthorized or dangerous actions. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:41 PM EST.*
