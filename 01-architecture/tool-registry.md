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
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `rag`, `wiki`, and `log` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Key Configuration Values

| Variable | Source | Purpose |
|----------|--------|---------|
| `ROUTER_URL` | `config.py` | Base URL for the local inference endpoint |
| `TRIAGE_SYSTEM` | Hardcoded in `router_triage.py` | System prompt for the LLM fallback classifier |
| `max_tokens: 6` | Hardcoded | Limits LLM response to a single tier word |
| `timeout: 2.5s` | Hardcoded | Caps triage latency on the fallback path |

### Guardrails

- The LLM fallback is constrained to return **only one word** (`CHAT`, `CODE`, or `STRATEGY`), preventing runaway generation.
- Prompt truncation at 500 characters for the LLM call keeps payload size predictable.
- The `temperature: 0.0` setting ensures deterministic classification.
- The final fallback defaults to CODE (the most capable general-purpose tier) rather than CHAT, avoiding silent downgrades.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael's supporting services are deployed through dedicated Ansible playbooks in `homelab-iac/`:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` (default) | — | `/opt/raphael-tts` |
| AI Master | (via `deploy_ai_master.yml`) | — | systemd-managed |

### Raphael AST Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Port:** `8003`
- Creates a Python venv at `/opt/raphael-mapper/venv`, installs dependencies, and registers a systemd unit named `raphael-mapper`.

### Raphael TTS (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user`)
- Installs system dependencies: `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- Uses **Piper** for text-to-speech with the `en_US-amy-medium` voice model (ONNX format, downloaded from HuggingFace).
- Install directories: `/opt/raphael-tts` and `/opt/piper`.

### AI Master (`deploy_ai_master.yml`)

- Deploys the primary AI orchestration service as a **systemd unit**, ensuring it starts on boot and restarts on failure.

### Router Triage Wiring

The `router_triage.py` module itself is imported by the main request handler. It reads `ROUTER_URL` from `config.py` and communicates with the local inference server over HTTP POST to `/chat/completions`. No systemd unit is needed for triage itself—it's a library call within the request pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM prompt to ground responses in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine optimized for edge devices. |
| **systemd** | The init system and service manager on Linux; manages daemon lifecycle (start, stop, restart, boot-time activation). |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **Ansible playbook** | A YAML file defining automated tasks and configurations to apply to remote hosts. |
| **`@mention`** | An explicit user override in a prompt (e.g., `@32b`) that forces routing to a specific tier regardless of content analysis. |
| **Waterfall classification** | A sequential decision process where each rule is checked in order; the first match wins, with later rules serving as fallbacks. |
| **`temperature: 0.0`** | An LLM parameter that eliminates randomness, producing deterministic output—critical for classification tasks. |
| **`max_tokens`**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:11 AM EST.*
