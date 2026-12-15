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
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think`, architecture, Ansible, multi-file surgery | 32B/35B-class model |

### Routing Decision Flow

The `classify_tier()` function in `router_triage.py` follows a strict priority cascade:

1. **Explicit `@mention` override** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool keyword triggers** — Words like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `log`, `restart` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Hard fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

## Configuration & Components

### Router Triage Configuration

The triage module reads its inference endpoint from `config.py` via the `ROUTER_URL` variable. The LLM fallback payload is hardcoded with:

- **Model:** `qwen2.5-3b-instruct`
- **Temperature:** `0.0` (deterministic)
- **Max tokens:** `6` (only enough for a single tier word)
- **System prompt:** Instructs the model to reply with exactly one word: `CHAT`, `CODE`, or `STRATEGY`

### Kanban Tool Modules

Each tool module in `ee-kanban-runner/app/tools/` is a self-contained Python file responsible for a single domain of operation. These modules are invoked by the AI agent after routing has determined which model handles the request. The tool suite covers the full operational surface: file manipulation, git workflows, root-cause analysis, trace inspection, domain verification, replay gating, state locking, architectural planning, and contract enforcement.

### Deployment Targets

The Raphael ecosystem deploys across multiple homelab nodes via Ansible playbooks:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### AST Repo & Web Contract Mapper (`deploy_mapper.yml`)

This playbook deploys the Raphael AST Mapper on `orin-nano`:

- Creates a system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up `/opt/raphael-mapper` with a Python virtual environment.
- Installs mapper dependencies and configures the service on **port 8003**.
- Runs under the `raphael` service user with `become: true`.

### TTS Server & Pipeline (`deploy_raphael_tts_ubuntu.yml`)

Deploys the Raphael Text-to-Speech pipeline on Ubuntu compute nodes (default target: `thinkpad-p53`):

- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Sets up `/opt/raphael-tts` and `/opt/piper` directories.
- Downloads the `en_US-amy-medium` Piper voice model (ONNX + JSON config) from Hugging Face.
- Runs under the `maynard` user (configurable via `ansible_user`).

### AI Master (`deploy_ai_master.yml`)

Deploys the AI Master service as a systemd unit, ensuring it starts on boot and restarts on failure. The playbook copies the systemd unit file to the appropriate path and enables the service.

### Guardrails Summary

The registry enforces guardrails at multiple levels:

- **Routing guardrails** prevent misrouted prompts via the layered triage cascade.
- **Tool-level guardrails** (replay gating, state locking, contract operations) prevent agents from executing destructive or out-of-scope actions.
- **Deployment guardrails** use Ansible's idempotent task design with `creates` flags and system user isolation to prevent drift and privilege escalation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and mapping. |
| **LLM** | Large Language Model — an AI model capable of understanding and generating text. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models. |
| **RAG** | Retrieval-Augmented Generation — a technique that enhances AI responses by fetching relevant context from external sources. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio. |
| **Kanban** | A workflow management methodology using visual boards to track work items through stages. |
| **Systemd** | The init system and service manager used on most modern Linux distributions. |
| **Ansible** | An automation tool for configuring and deploying software across multiple machines using YAML playbooks. |
| **Piper** | A fast, local neural TTS system used here for voice generation. |
| **Tier** | A classification level (CHAT, CODE, STRATEGY) determining which model and tools handle a request. |
| **Guardrail** | A constraint

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:56 AM EST.*
