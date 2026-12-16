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

### Router Triage Decision Layers

The `classify_tier()` function in `router_triage.py` applies a strict cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Length heuristic** — Prompts of 601+ characters auto-escalate to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it's classified CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
6. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

| Module | Purpose |
|--------|---------|
| `file_ops.py` | Read/write homelab files |
| `git_ops.py` | Git clone, commit, push |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace and audit operations |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning ops |
| `contract_ops.py` | Contract validation ops |
| `heartbeat_ops.py` | Node heartbeat monitoring |

### Key Configuration

- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one word: CHAT, CODE, or STRATEGY.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | default |
| AI Master (systemd) | per playbook | varies |

### Ansible Playbooks

Three primary deployment playbooks manage Raphael services:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs dependencies. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and pipeline on `thinkpad-p53` (or a configurable `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, targeting the appropriate compute node.

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the target host's systemd directory. Each Raphael service runs under a dedicated system user with `/usr/sbin/nologin` shell and no home directory, following least-privilege conventions.

### Guardrails Summary

- **No external dependencies** in triage—only `urllib` and `json` from the standard library.
- **Timeout enforcement** — The LLM fallback call has a hard 2.5-second timeout.
- **Deterministic fallback** — If the LLM is unreachable, the function falls back to keyword matching and defaults to CODE, preventing silent failures.
- **Prompt truncation** — User prompts are capped at 500 characters for the LLM call to bound token usage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code. |
| **RCA** | Root Cause Analysis — a method of problem diagnosis to identify the fundamental cause of a fault. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies external knowledge to an LLM at inference time. |
| **vLLM** | A high-performance library for serving LLMs with optimized GPU memory management. |
| **Ollama** | A local runtime for running open-weight LLMs on consumer hardware. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **venv** | Python virtual environment — an isolated directory tree containing a Python installation. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices like the Jetson Nano. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML play

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:44 AM EST.*
