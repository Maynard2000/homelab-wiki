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

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` applies a cascading decision pipeline:

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd` immediately classify as STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool-trigger CODE classification** — Keywords like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `log`, `wiki`, `rag`, or `inventory` route to CODE.
5. **LLM fallback** — Ambiguous prompts are sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers and defaults to CODE.

### Kanban Tool Modules

The `ee-kanban-runner/app/tools/` package exposes discrete capabilities as importable Python modules:

| Module | Purpose |
|--------|---------|
| `file_ops.py` | File read/write/create operations |
| `git_ops.py` | Git clone, commit, push, diff |
| `rca_ops.py` | Root-cause analysis workflows |
| `dom_verify.py` | Domain/DNS verification checks |
| `replay_gate.py` | Replay-attack gating logic |
| `state_lock.py` | Concurrency-safe state locking |

These modules are invoked by the kanban runner after routing, forming the execution layer beneath the triage classifier.

### Deployment Playbooks

Raphael services are deployed via Ansible playbooks targeting specific homelab hosts:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (various) | — | systemd-managed |

The mapper playbook (`deploy_mapper.yml`) creates a system user `raphael`, sets up a Python venv at `/opt/raphael-mapper/venv`, and installs dependencies. The TTS playbook (`deploy_raphael_tts_ubuntu.yml`) installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and downloads the Piper voice model (`en_US-amy-medium`) from HuggingFace. The AI Master playbook (`deploy_ai_master.yml`) provisions a systemd unit for the core inference service.

## Deployment & Wiring

### Ports & Services

| Hostname | Service | Port |
|----------|---------|------|
| `orin-nano` | Raphael AST Mapper | 8003 |
| Local inference | Router triage endpoint | `ROUTER_URL` (config) |

### Systemd & User Setup

All Raphael services run under a dedicated system user (`raphael`) with `/usr/sbin/nologin` shell and no home directory. Each service gets its own install directory under `/opt/` with a Python virtual environment. The AI Master service is managed as a systemd unit copied into place by the `deploy_ai_master.yml` playbook.

### Playbook Execution

Playbooks are stored in `homelab-iac/playbooks/` and target hosts via Ansible inventory groups. The TTS playbook accepts a `target_worker` variable defaulting to `thinkpad-p53`. The mapper playbook targets `orin-nano` exclusively. All playbooks use `become: true` for privilege escalation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RCA** | Root-Cause Analysis — systematic identification of the underlying cause of a fault or failure |
| **TTS** | Text-to-Speech — converting written text into spoken audio output |
| **AST** | Abstract Syntax Tree — structural representation of source code used for analysis |
| **LLM** | Large Language Model — AI model capable of understanding and generating text |
| **DNS** | Domain Name System — the internet's directory translating domain names to IPs |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts |
| **systemd** | Linux init system and service manager responsible for starting/monitoring daemons |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Kanban** | Visual workflow management system tracking tasks through stages |
| **TRIAGE** | Rapid classification of incoming requests to determine priority and routing |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment |
| **RAG** | Retrieval-Augmented Generation — enhancing LLM responses with external knowledge retrieval |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:59 AM EST.*
