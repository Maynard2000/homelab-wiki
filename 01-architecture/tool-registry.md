# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Kanban Tool Modules (`ee-kanban-runner/app/tools/`)** — A suite of Python modules providing file operations (`file_ops.py`), git operations (`git_ops.py`), root-cause analysis (`rca_ops.py`), trace operations (`trace_ops.py`), domain verification (`dom_verify.py`), replay gating (`replay_gate.py`), state locking (`state_lock.py`), architect operations (`architect_ops.py`), and contract operations (`contract_ops.py`). These are the executable tools the AI agents invoke once a prompt has been routed and dispatched.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, architecture, Ansible | 32B+ model |

## Configuration & Components

### Router Triage Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT guard** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart`, and `wiki` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0` for deterministic classification. The response is parsed for the first matching tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` maps to a specific operational domain:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `trace_ops.py` | Trace capture and inspection |
| `dom_verify.py` | Domain/endpoint verification |
| `replay_gate.py` | Replay attack gating |
| `state_lock.py` | State locking for concurrency |
| `architect_ops.py` | Architecture planning tasks |
| `contract_ops.py` | Contract validation |

### Guardrails

- **No external HTTP calls** from triage—only `urllib` to the local inference endpoint.
- **Deterministic LLM settings** — `temperature: 0.0`, `max_tokens: 6` ensures reproducible tier classification.
- **Prompt truncation** — User prompts are capped at 500 characters before LLM submission to bound latency.
- **Graceful degradation** — If the LLM fallback fails, the system falls back to keyword matching rather than erroring.

## Deployment & Wiring

### Ports & Hosts

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | default |
| Router Inference | local node | per `ROUTER_URL` |

### Ansible Playbooks

Deployment is managed through dedicated playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` with `/usr/sbin/nologin`, sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs as service `raphael-mapper` on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on the Ubuntu compute node (default target: `thinkpad-p53`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded HuggingFace URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file copied to the target host.

### Systemd Integration

Services run under dedicated system users with `become: true` privilege escalation. The `deploy_ai_master.yml` playbook copies systemd unit files to ensure services start on boot and restart on failure. All services use `create_home: false` and `shell: /usr/sbin/nologin` for security hardening.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, grounding its output in real data. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. The Raphael TTS server uses the Piper engine for this. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to understand and generate human-like text. |
| **Venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its dependencies, preventing conflicts between projects. |
| **Systemd** | The init system and service manager on most modern Linux distributions; it manages how daemons start, stop, and restart. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and deploy software across multiple machines over SSH. |
| **Kanban** | A workflow management method using visual boards (columns like "To Do," "In Progress," "Done") to track work items through completion stages. |
| **RCA** | Root-Cause Analysis — a systematic process for identifying the underlying cause of a fault or problem rather than just treating symptoms. |
| **Guardrails** | Safety constraints built into an AI system to prevent unintended behavior, such as c

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:16 AM EST.*
