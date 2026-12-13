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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately classify as STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms such as `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `rag`, `wiki`, `service`, `gpu`, and `inventory` route to CODE.
5. **Local model fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `TRIAGE_SYSTEM` | System prompt string | Instructs the 3B model to reply with exactly one tier word |
| `ROUTER_URL` | From `config.py` | Base URL for the local inference endpoint |
| Timeout | 2.5 seconds | Hard cap on fallback model call |
| Prompt truncation | 500 chars | Limits payload sent to triage model |

## Deployment & Wiring

### Service Deployment via Ansible

The Raphael ecosystem deploys across multiple hosts using dedicated Ansible playbooks:

| Host | Playbook | Port | Service Name |
|------|----------|------|--------------|
| `orin-nano` | `deploy_mapper.yml` | 8003 | raphael-mapper |
| `thinkpad-p53` | `deploy_raphael_tts_ubuntu.yml` | — | raphael-tts |
| Various | `deploy_ai_master.yml` | — | ai-master |

### Key Deployment Details

**Raphael AST Repo & Web Contract Mapper (`orin-nano`):**
- Runs as system user `raphael` (nologin shell, no home directory).
- Installed to `/opt/raphael-mapper` with a dedicated Python venv.
- Listens on port **8003**.
- Deployed via `homelab-iac/deploy_mapper.yml` with `become: true`.

**Raphael TTS Server (`thinkpad-p53`):**
- Installed to `/opt/raphael-tts` with Piper at `/opt/piper`.
- Uses voice model `en_US-amy-medium` (ONNX format from HuggingFace).
- System dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`.
- Target worker is configurable via `target_worker` variable, defaulting to `thinkpad-p53`.

**AI Master:**
- Deployed via `deploy_ai_master.yml` with a systemd unit file copied to the target host.
- Serves as the primary inference endpoint referenced by `ROUTER_URL` in the triage config.

### Systemd & Process Management

All Raphael services run under systemd. The `deploy_ai_master.yml` playbook copies unit files to the appropriate systemd directory. The mapper service on `orin-nano` runs as the `raphael` system user with restricted privileges. The TTS pipeline on `thinkpad-p53` runs under the deploy user (default `maynard`).

### Network Topology

The triage router communicates with the inference endpoint via HTTP POST to `{ROUTER_URL}/chat/completions` using a standard OpenAI-compatible API format. No TLS termination or reverse proxy is required on the local network—the 2.5-second timeout ensures graceful degradation if the inference node is unreachable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before the model generates a response. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS system optimized for edge devices. |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages. |
| **systemd** | The init system and service manager on modern Linux distributions; manages daemons, startup order, and logging. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and deploy software across remote hosts over SSH. |
| **`become: true`** | An Ansible directive meaning "run this task with elevated privileges" (typically sudo/root). |
| **`ROUTER_URL`** | The base HTTP URL of the local LLM inference server, imported from `config.py`. |
| **Tier** | A classification level (CHAT, CODE, STRATEGY) determining which model and toolchain handles a request. |
| **Guardrail** | A constraint or rule that prevents misrouting, excessive resource use, or unsafe operations. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **`max_tokens: 6`** | Limits the triage model's output to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:06 AM EST.*
