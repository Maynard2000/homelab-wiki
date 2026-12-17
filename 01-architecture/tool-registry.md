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

`router_triage.py` evaluates every prompt through a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY.
2. **Length heuristic** — Prompts ≥601 characters are unconditionally routed to STRATEGY.
3. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
4. **Short-prompt CHAT guard** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
5. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `rag`, `log` route to CODE.
6. **LLM fallback** — The prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
7. **Final fallback** — If the LLM call fails or returns an unrecognised word, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions that AI agents call during task execution:

| Module | Responsibility |
|--------|---------------|
| `file_ops.py` | Read, write, patch files |
| `git_ops.py` | Clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain and DNS verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | Concurrency state locking |
| `architect_ops.py` | Architecture-level operations |
| `contract_ops.py` | Contract validation |
| `heartbeat_ops.py` | Service heartbeat monitoring |

### Key Configuration Values

- **`ROUTER_URL`** — Imported from `config.py`; points to the local OpenAI-compatible inference endpoint.
- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model, instructing it to reply with exactly one word: CHAT, CODE, or STRATEGY.
- **`max_tokens: 6`** — Keeps the fallback LLM response minimal and fast.
- **`temperature: 0.0`** — Ensures deterministic classification.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

Three primary playbooks govern deployment:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the TTS server and Piper voice pipeline to a compute node (defaults to `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` ONNX voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI master service with a systemd unit file.

### Systemd Integration

Services are managed via systemd units deployed by Ansible. The `deploy_ai_master.yml` playbook copies unit files to the target host's systemd directory. The mapper service runs under the dedicated `raphael` system user with no login shell, following least-privilege principles.

### Guardrails Summary

The registry enforces guardrails at two levels:

- **Routing guardrails** — The triage cascade prevents misrouted prompts from consuming expensive model resources. Short conversational messages never hit the 32B model; architecture prompts never get downgraded to a 3B model.
- **Execution guardrails** — Kanban tool modules like `state_lock.py` and `replay_gate.py` prevent concurrent conflicts and replay attacks during automated task execution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, grounding its output in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping without executing the code. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models so they can run across different frameworks and hardware. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to understand and generate human-like language. |
| **DNS** | Domain Name System — the internet's phonebook, translating domain names into IP addresses. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts between projects. |
| **systemd** | The init system and service manager on most Linux distributions; it

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:26 AM EST.*
