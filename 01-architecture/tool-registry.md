# Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG indexing, and tool discovery. These modules feed context back into the routing pipeline so tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

1. **Explicit `@mention` overrides** — `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompt length ≥ 601 chars → STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` force STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or exception, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Known Hostnames & File Extensions

The triage logic references these known targets to prevent short prompts from being misrouted:

| Hostname | Hostname | Hostname |
|----------|----------|----------|
| `ai-master` | `z170n` | `agx-orin` |
| `orin-nano` | `pihole` | `sandbox` |
| `appliance` | `worker-01` | `cluster` |

File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also count as known targets.

### TTS & Mapper Services

Two ancillary services integrate with the registry's toolchain:

- **Raphael TTS** — Deployed via `deploy_raphael_tts_ubuntu.yml` to a compute node (default: `thinkpad-p53`). Installs Piper TTS with the `en_US-amy-medium` voice model, plus `ffmpeg`, `yt-dlp`, and `espeak-ng` dependencies. Runs from `/opt/raphael-tts`.
- **Raphael AST Repo & Web Contract Mapper** — Deployed via `deploy_mapper.yml` to `orin-nano`. Runs as a systemd service (`raphael-mapper`) under a dedicated system user on port **8003**, installed to `/opt/raphael-mapper` with its own Python venv.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| Router LLM endpoint | local inference | via `ROUTER_URL` |

### Systemd & Service Accounts

The mapper playbook creates a system user `raphael` with `/usr/sbin/nologin` shell and no home directory. A systemd unit is deployed via `ansible.builtin.copy` to ensure the service starts on boot. The TTS service runs under the `ansible_user` (default: `maynard`) on the target worker node.

### Ansible Playbooks

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `deploy_mapper.yml` | `orin-nano` | AST mapper service |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | TTS pipeline |
| `deploy_ai_master.yml` | ai-master | Core AI master service |

All playbooks use `become: true` for privilege escalation and follow a consistent pattern: create user → create directory → set up venv → install dependencies → deploy systemd unit.

### Guardrails Summary

- **No external API calls** — Triage uses only `urllib` to hit the local inference endpoint.
- **Timeout enforcement** — 2.5-second timeout on the LLM fallback call prevents blocking.
- **Deterministic fallback** — If the LLM fails, the system falls back to keyword matching with a safe default of CODE.
- **Prompt truncation** — User prompts are capped at 500 chars for the LLM call to control token usage.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to improve accuracy. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B parameters) used for inference. |
| **venv** | Python Virtual Environment — an isolated Python installation to avoid dependency conflicts. |
| **systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart. |
| **Triage** | Rapid classification of incoming requests to determine the appropriate processing path. |
| **Guardrails** | Safety constraints that prevent misrouting, timeout hangs, or unintended external calls. |
| **Piper** | A fast, local neural TTS engine used for the Raphael voice pipeline. |
| **`become: true`** | An Ansible directive meaning "run this task with elevated (sudo) privileges." |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:50 PM EST.*
