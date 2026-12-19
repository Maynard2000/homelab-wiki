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

1. **Explicit `@mention` overrides** — `@router` / `@3b` → CHAT; `@14b` / `@tactician` → CODE; `@32b` / `@35b` / `@strategist` / `@think` → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately escalate to STRATEGY.
3. **Short-message heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **Fallback LLM call** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout, `max_tokens: 6`, and `temperature: 0.0` for deterministic classification.
6. **Final fallback** — If the LLM call fails or returns an unrecognised response, the function re-checks strategy triggers; if none match, it defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.ROUTER_URL`. The system prompt (`TRIAGE_SYSTEM`) instructs the fallback model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`. The prompt is truncated to 500 characters before submission to keep inference fast.

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call after routing. Key modules include:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read, write, and manage files |
| `git_ops.py` | Git operations (clone, commit, push) |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and log inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay gating for idempotent runs |
| `state_lock.py` | State locking to prevent conflicts |
| `architect_ops.py` | Architecture-level planning ops |
| `contract_ops.py` | Contract validation between services |
| `heartbeat_ops.py` | Heartbeat and health monitoring |

### Deployment Playbooks

The homelab deploys Raphael-related services via Ansible playbooks targeting specific nodes:

| Playbook | Target Host | Service / Port |
|----------|------------|----------------|
| `deploy_mapper.yml` | `orin-nano` | raphael-mapper :8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | raphael-tts (Piper) |
| `deploy_ai_master.yml` | (varies) | ai-master systemd unit |

The **Raphael AST Repo & Web Contract Mapper** (`deploy_mapper.yml`) runs on `orin-nano` under a dedicated system user `raphael` with `/opt/raphael-mapper` as the install directory, using a Python virtual environment and serving on port **8003**.

The **Raphael TTS Server** (`deploy_raphael_tts_ubuntu.yml`) deploys to `thinkpad-p53` (configurable via `target_worker`), installing `ffmpeg`, `yt-dlp`, `espeak-ng`, and other dependencies. It uses the **Piper** TTS engine with the `en_US-amy-medium` voice model, downloading ONNX weights from Hugging Face. The install directory is `/opt/raphael-tts` with Piper at `/opt/piper`.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| raphael-mapper | `orin-nano` | 8003 |
| raphael-tts | `thinkpad-p53` | (default Piper) |
| ai-master | (per playbook) | systemd-managed |

### Systemd & User Setup

The `deploy_mapper.yml` playbook creates a system user (`raphael`) with `/usr/sbin/nologin` shell, sets up the install directory at `/opt/raphael-mapper` with `0755` permissions, and provisions a Python venv. The `deploy_ai_master.yml` playbook copies a systemd unit file for the ai-master service.

### Playbook Variables

- **`target_worker`** — Controls which node receives the TTS deployment (defaults to `thinkpad-p53`).
- **`service_user`** / **`raphael_user`** — Service account names; defaults to `raphael` or `ansible_user`.
- **`voice_model`** — Piper voice model identifier (`en_US-amy-medium`).
- **`onnx_url_b64`** / **`json_url_b64`** — Base64-encoded Hugging Face URLs for voice model weights.

### Guardrails Summary

The registry enforces guardrails at multiple layers: the triage classifier prevents misrouted prompts from consuming expensive model resources; the `replay_gate.py` module ensures idempotent execution; `state_lock.py` prevents concurrent conflicting operations; and `contract_ops.py` validates inter-service contracts before execution proceeds.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for analysis |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **LLM** | Large Language Model — the AI models that process and generate text |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:12 AM EST.*
