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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, prompts ≥601 chars | 32B+ model |

## Configuration & Components

### Router Triage Logic (`router_triage.py`)

The classifier follows a strict waterfall:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, `@think`, or any prompt ≥601 characters forces STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `restart`, `wiki`, `log` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with `max_tokens: 6`, `temperature: 0.0`, and a 2.5-second timeout. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the classifier re-checks strategy triggers and defaults to CODE.

The system prompt (`TRIAGE_SYSTEM`) instructs the model to reply with exactly one word. The prompt is truncated to 500 characters before submission.

### Kanban Tool Modules

Each module in `ee-kanban-runner/app/tools/` is a self-contained Python file exposing functions the AI agent can invoke. Recent changes to `architect_ops.py` indicate active development on the architecture-planning toolset. These modules handle the execution side—once triage routes a prompt to CODE or STRATEGY, the relevant tool module performs the actual work (file writes, git commits, RCA, domain checks, etc.).

## Deployment & Wiring

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS Server | `thinkpad-p53` | (default) |

### Ansible Playbooks

**`deploy_mapper.yml`** deploys the Raphael AST Repo & Web Contract Mapper to `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Installs to `/opt/raphael-mapper` with a Python virtual environment.
- Runs as a systemd service named `raphael-mapper` on port 8003.

**`deploy_raphael_tts_ubuntu.yml`** deploys the TTS pipeline to `thinkpad-p53` (or a configurable `target_worker`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up Piper TTS with voice model `en_US-amy-medium` (ONNX format).
- Installs to `/opt/raphael-tts` with a separate `/opt/piper` directory for the inference engine.

**`deploy_ai_master.yml`** handles the core AI master service deployment, including systemd unit file creation.

### Inference Endpoint

The router triage module connects to `ROUTER_URL` (configured in `config.py`) which serves the `qwen2.5-3b-instruct` model via an OpenAI-compatible `/chat/completions` endpoint. This is the only external call made during triage—everything else is pure Python string matching.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **RCA** | Root Cause Analysis — systematic process for identifying the underlying cause of a fault. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **LLM** | Large Language Model — a neural network trained on text that can generate and classify language. |
| **Triage** | Rapid classification/prioritization of incoming requests to determine handling path. |
| **Kanban** | A visual workflow management method; here refers to the task-runner framework executing AI tool calls. |
| **Systemd** | The init system and service manager on Linux; manages daemon lifecycle (start, stop, restart). |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **Piper** | A fast, local neural TTS engine optimized for edge hardware. |
| **Guardrails** | Constraints and rules that prevent AI agents from taking unauthorized or unsafe actions. |
| **Waterfall** | A sequential decision pattern where each layer is checked in order until one matches. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:02 AM EST.*
