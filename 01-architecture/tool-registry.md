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

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. A prompt ≥ 601 characters also auto-escalates to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, `restart`, and `inventory` route to CODE.
5. **Fallback LLM call** — For anything still ambiguous, a JSON payload is POSTed to the local inference endpoint (`ROUTER_URL/chat/completions`) using `qwen2.5-3b-instruct` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing parseable, the function re-checks strategy triggers and defaults to CODE.

### Key Configuration Values

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for local inference endpoint |
| `TRIAGE_SYSTEM` | Hardcoded in `router_triage.py` | System prompt for fallback LLM classifier |
| `max_tokens: 6` | Hardcoded | Limits fallback response to a single tier word |

### Deployed Raphael Services

The registry ecosystem includes several Ansible-managed services across the homelab:

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper (`raphael-mapper`) | `orin-nano` | 8003 |
| Raphael TTS Server (`raphael-tts`) | `thinkpad-p53` | — |
| AI Master | (per `deploy_ai_master.yml`) | — |

The **Raphael AST Mapper** runs as a systemd service under a dedicated system user (`raphael`), installed to `/opt/raphael-mapper` with its own Python venv. The **Raphael TTS Server** uses Piper with the `en_US-amy-medium` voice model, installed to `/opt/raphael-tts` alongside `/opt/piper`, and depends on `ffmpeg`, `yt-dlp`, and `espeak-ng`.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target Host | Key Details |
|----------|-------------|-------------|
| `deploy_mapper.yml` | `orin-nano` | Creates system user, venv, port 8003 |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Installs ffmpeg, espeak-ng, Piper |
| `deploy_ai_master.yml` | (worker) | Deploys systemd unit for AI Master |

All playbooks use `become: true` for privilege escalation. The TTS playbook accepts a `target_worker` variable defaulting to `thinkpad-p53`. The mapper playbook defines `service_port: 8003` and runs the service as the `raphael` system user with `/usr/sbin/nologin` shell.

### Port & Service Map

| Service | Hostname (`IP`) | Port |
|---------|-----------------|------|
| Raphael AST Mapper | `orin-nano` | 8003 |
| Raphael TTS | `thinkpad-p53` | (Piper default) |
| Router Inference | (local endpoint via `ROUTER_URL`) | (inference server port) |

### Guardrails Summary

- **No external API calls** — Triage uses only `urllib` to a local endpoint.
- **Timeout enforcement** — The fallback LLM call has a hard 2.5-second timeout.
- **Deterministic fallback** — If the LLM fails, the function falls back to keyword matching and defaults to CODE (the safest middle tier).
- **Prompt length cap** — Only the first 500 characters of the prompt are sent to the fallback model, keeping payloads small.
- **System user isolation** — Deployed services run under dedicated non-login system users.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM context before generation. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **LLM** | Large Language Model — the AI model class powering inference (e.g., Qwen 2.5). |
| **systemd** | The init system and service manager on Linux; manages daemon lifecycle. |
| **venv** | Python virtual environment — an isolated directory for Python packages. |
| **Ansible** | An automation tool for provisioning and configuration management using YAML playbooks. |
| **`become: true`** | Ansible directive to escalate privileges (run as root/sudo). |
| **Tier** | A routing classification (CHAT/CODE/STRATEGY) determining which model handles a request. |
| **Waterfall** | A sequential decision pattern where each check either resolves the classification or passes to the next. |
| **`ROUTER_URL`** | Configuration variable pointing to the local OpenAI-compatible inference endpoint. |
| **Guardrail** | A constraint or safety check preventing misrouting, timeout, or uncontrolled resource use. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:03 AM EST.*
