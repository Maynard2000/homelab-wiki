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

The `classify_tier()` function follows a strict waterfall:

1. **Explicit `@mention` override** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword scan** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT gate** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified CHAT.
4. **Tool keyword scan** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart` route to CODE.
5. **LLM fallback** — A JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words.
6. **Final fallback** — If the LLM call fails or returns an unparseable result, the function re-checks strategy triggers; if none match, it defaults to **CODE**.

## Configuration & Components

### Router Triage Configuration

The triage module imports `ROUTER_URL` from a `config` module, pointing to the local inference server's OpenAI-compatible endpoint. The system prompt embedded in `TRIAGE_SYSTEM` instructs the model to reply with exactly one word. The prompt is truncated to 500 characters before submission to keep inference fast.

### Deployment Targets

The registry and its supporting services deploy across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port | Install Path |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master (systemd) | per playbook | — | managed via unit |

### TTS Pipeline Dependencies

The TTS deployment (`deploy_raphael_tts_ubuntu.yml`) installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, and `python3-pip` via apt. It uses the **Piper** TTS engine with the `en_US-amy-medium` voice model, downloading ONNX weights and JSON config from Hugging Face.

### AST Mapper Service

The `deploy_mapper.yml` playbook creates a dedicated system user (`raphael`, shell `/usr/sbin/nologin`), sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and deploys the Raphael AST Repo & Web Contract Mapper as a systemd-managed service on port **8003**.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_mapper.yml` | `orin-nano` | AST mapper on port 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS pipeline |
| `deploy_ai_master.yml` | worker node | AI master systemd unit |

### Systemd & Service Management

The AI Master playbook copies a systemd unit file to the target host. The AST Mapper runs under the `raphael` system user with `become: true` for privilege escalation. The TTS server runs under the `maynard` user (or `ansible_user` override) with its own virtual environment.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| AST Mapper | 8003 | HTTP |
| Inference (router) | via `ROUTER_URL` | HTTP/JSON |

### Guardrails Summary

- **No external API calls** — triage uses only `urllib` to the local endpoint.
- **Deterministic fallback** — if the LLM is unreachable, the function defaults to CODE (or STRATEGY if triggers match), preventing silent failures.
- **Prompt length cap** — 601-character auto-escalation to STRATEGY prevents long prompts from hitting smaller models.
- **State locking** (`state_lock.py`) and **replay gating** (`replay_gate.py`) prevent duplicate or conflicting tool executions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault |
| **LLM** | Large Language Model — a neural network trained on text to generate and understand language |
| **Triage** | Rapid classification/prioritization of incoming requests to determine routing |
| **Kanban** | A visual workflow management method; here refers to the tool-runner module suite |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment |
| **systemd** | The init system and service manager on modern Linux distributions |
| **Ansible** | An agentless automation tool for configuration management and application deployment |
| **venv** | Python virtual environment — an isolated directory for Python packages |
| **`become: true`** | Ansible directive to escalate privileges (typically to root) for a task |
| **Guardrails** | Safety constraints that prevent misrouting, duplicate execution, or unbounded resource use |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:09 PM EST.*
