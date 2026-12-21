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
| CHAT | Greetings, `@router`, `@3b`, short msgs ≤4 words | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git/file ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, architecture, multi-file | 32B+ model |

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` or prompt length ≥601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` force CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The system prompt sent to the fallback model is hardcoded in `TRIAGE_SYSTEM` and instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`.

Key configuration points:

- **`ROUTER_URL`** — Base URL of the local OpenAI-compatible inference server (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The classification system prompt embedded in the script.
- **Timeout** — 2.5 seconds on the `urllib.request.urlopen` call.
- **Prompt truncation** — User prompts are truncated to 500 characters before sending to the fallback model.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python module. The registry dispatches to the appropriate module based on the routed tier and the specific operation requested. These modules handle:

- **`file_ops.py`** — Read, write, and manipulate files on target hosts.
- **`git_ops.py`** — Git clone, pull, commit, and push operations.
- **`rca_ops.py`** — Root-cause analysis workflows.
- **`trace_ops.py`** — Distributed trace retrieval and analysis.
- **`dom_verify.py`** — Domain and DNS verification checks.
- **`replay_gate.py`** — Replay attack gating and validation.
- **`state_lock.py`** — State locking to prevent concurrent conflicting operations.
- **`architect_ops.py`** — High-level architecture planning operations.
- **`contract_ops.py`** — Contract validation between services.
- **`heartbeat_ops.py`** — Service heartbeat monitoring and reporting.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | varies |
| AI Master (systemd) | per playbook | varies |

### Ansible Playbooks

Three primary deployment playbooks manage the Raphael ecosystem:

**`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` with `/usr/sbin/nologin` shell, sets up the install directory at `/opt/raphael-mapper`, creates a Python virtual environment, and installs mapper dependencies. The service runs on port **8003**.

**`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on a configurable target worker (defaults to `thinkpad-p53`). Installs system dependencies including `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `python3-pip`. Sets up Piper TTS with the `en_US-amy-medium` voice model, downloading ONNX and JSON model files from Hugging Face. Install directory: `/opt/raphael-tts` with Piper at `/opt/piper`.

**`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file. Copies the systemd unit to the appropriate path and configures the service for automatic startup.

### Systemd Integration

Services are managed via systemd units deployed through Ansible. The `deploy_ai_master.yml` playbook handles unit file creation and service enablement. Each service runs under a dedicated system user for security isolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **DNS** | Domain Name System — the internet's phonebook translating domain names to IP addresses |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, often used for AI inference |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RCA** | Root Cause Analysis — a method of problem identification to find the underlying cause of faults |
| **RAG** | Retrieval-Augmented Generation — a technique combining search/retrieval with LLM generation |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active processes |
| **TTS** | Text-to-Speech — technology converting written text into spoken audio |
| **Triage** | The process of quickly classifying and priorit

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:49 PM EST.*
