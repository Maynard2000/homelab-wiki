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

### Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" force STRATEGY.
3. **Short-message heuristic** — Messages ≤4 words with no known target keywords (hostnames, file extensions) default to CHAT.
4. **Tool keyword triggers** — Words like "hardware", "ram", "status", "health", "deploy", "git", "service", "gpu" route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`.
6. **Final fallback** — If the LLM call fails or returns an unrecognised word, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible `/chat/completions` endpoint. The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. Temperature is set to `0.0` for deterministic classification.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/edit operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/URL verification |
| `replay_gate.py` | Replay gating for idempotency |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture planning operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Heartbeat/health monitoring |

### Guardrails

- **No external dependencies** in the router—only `json` and `urllib.request` from the standard library.
- **Prompt truncation** — The fallback LLM call truncates input to 500 characters (`p[:500]`) to bound latency.
- **Timeout enforcement** — The `urlopen` call uses a 2.5-second timeout; on any exception, the function falls through to the keyword-based final fallback.
- **Deterministic output** — `max_tokens: 6` and `temperature: 0.0` ensure the classifier model produces a single-word, repeatable result.

## Deployment & Wiring

### Ports & Hosts

| Hostname (`IP`) | Service | Port |
|------------------|---------|------|
| `orin-nano` | Raphael AST Repo & Web Contract Mapper | 8003 |
| `thinkpad-p53` | Raphael TTS Server & Pipeline | (default) |

### Ansible Playbooks

Three playbooks manage deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as `become: true` with service name `raphael-mapper` on port `8003`.

- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline to a configurable target worker (defaults to `thinkpad-p53`). Installs system dependencies via apt: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`. Sets up `/opt/raphael-tts` and `/opt/piper` directories. Uses the `en_US-amy-medium` Piper voice model, downloaded from Hugging Face via base64-encoded URLs.

- **`deploy_ai_master.yml`** — Deploys the AI Master service, including a systemd unit file copied to the target host via `ansible.builtin.copy`.

### Systemd Integration

The AI Master deployment creates a systemd unit for persistent service management. The mapper service on `orin-nano` runs under the dedicated `raphael` system user with a nologin shell, ensuring minimal attack surface. All playbooks use `become: true` for privilege escalation during installation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language (e.g., Qwen, GPT). |
| **RCA** | Root Cause Analysis — a method for identifying the underlying cause of faults or problems in systems. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM generation with external knowledge retrieval. |
| **Kanban** | A visual workflow management method; here it refers to the task runner that executes AI agent tool calls. |
| **Idempotency** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:44 AM EST.*
