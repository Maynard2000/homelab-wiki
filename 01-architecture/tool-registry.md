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

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `search`, `rag`, `wiki`, `log` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, list, delete files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |
| `architect_ops.py` | Architecture diagram generation |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one word: CHAT, CODE, or STRATEGY.
- **`known_targets`** — A tuple of hostnames (`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`) and file extensions (`.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) used to distinguish meaningful short prompts from casual chat.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | varies |

### Ansible Playbooks

Deployment is managed through Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Runs as a systemd service named `raphael-mapper` on port 8003.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from HuggingFace.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each deployed service runs under systemd with a dedicated system user (`raphael` with `/usr/sbin/nologin` shell). The playbook for the mapper creates the unit via `ansible.builtin.copy` targeting the systemd unit directory. Services are configured to start on boot and restart on failure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the AI retrieves relevant documents before generating a response, grounding answers in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **DNS** | Domain Name System — the internet's phonebook that translates domain names to IP addresses. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., qwen2.5-3b-instruct). |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring daemons. |
| **Ansible** | An automation tool for provisioning and managing servers using YAML playbooks. |
| **Kanban** | A visual task management workflow; here it refers to the task runner that executes AI agent work items. |
| **Triage**

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:59 PM EST.*
