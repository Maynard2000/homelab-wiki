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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, msgs ≥601 chars | 32B+ model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥601 characters → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu", "restart" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unrecognised response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a local `config` module, pointing to the inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` exposes discrete operations:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating logic |
| `state_lock.py` | State locking for concurrent ops |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation and enforcement |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Guardrails

- **Deterministic classification** — Temperature is set to `0.0` on the fallback LLM call to eliminate randomness.
- **Timeout enforcement** — The `urllib` request uses a hard 2.5-second timeout; failures fall through to the keyword-based default rather than blocking.
- **Single-tier output** — The classifier always returns exactly one tier word, preventing ambiguous multi-route dispatch.
- **State locking** — `state_lock.py` prevents concurrent tool invocations from corrupting shared state during multi-step operations.

## Deployment & Wiring

### Ports & Hosts

| Hostname (`IP`) | Service | Port |
|------------------|---------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | (default) |

### Ansible Playbooks

Three primary playbooks handle deployment:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the mapper application. Runs as service `raphael-mapper` on port `8003`.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `python3`, `espeak-ng`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and deploys the Piper voice model (`en_US-amy-medium`).
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file, ensuring the core orchestration layer starts on boot.

### Systemd Integration

Services are managed via systemd units deployed by the Ansible playbooks. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd directory, enabling automatic restart on failure and boot-time activation. The `raphael-mapper` service on `orin-nano` runs under the dedicated `raphael` system user with `/usr/sbin/nologin` shell for security hardening.

### Directory Layout

| Path | Purpose |
|------|---------|
| `/opt/raphael-mapper` | AST Repo & Web Contract Mapper install |
| `/opt/raphael-tts` | TTS server and pipeline |
| `/opt/piper` | Piper voice model runtime |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and code mapping. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **LLM** | Large Language Model — an AI model trained on vast text data to understand and generate human-like language. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names to IP addresses. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:27 AM EST.*
