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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `restart`, `service`, `gpu`, and `list` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `TRIAGE_SYSTEM` | System prompt string | Instructs the 3B model to reply with exactly one tier word |
| `ROUTER_URL` | From `config.py` | Base URL of the local inference endpoint |
| Timeout | 2.5 s | Hard cap on LLM fallback latency |
| `max_tokens` | 6 | Limits fallback response to a single word |

### Known Hostnames & File Extensions

The classifier recognises these hostnames to prevent short-prompt CHAT misclassification: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also count as known targets.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael services are deployed through dedicated Ansible playbooks in `homelab-iac/`:

| Playbook | Target Host | Port | Service Name |
|----------|-------------|------|--------------|
| `deploy_mapper.yml` | `orin-nano` | 8003 | raphael-mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | — | raphael-tts |
| `deploy_ai_master.yml` | (varies) | — | ai-master |

### deploy_mapper.yml

Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Key details:

- **Service user:** `raphael` (system user, `/usr/sbin/nologin`, no home directory)
- **Install directory:** `/opt/raphael-mapper`
- **Python venv:** Created at `/opt/raphael-mapper/venv`
- **Port:** `8003`
- **Tasks:** Creates system user → creates install dir → provisions venv → installs Python packages

### deploy_raphael_tts_ubuntu.yml

Deploys the Raphael TTS (Text-to-Speech) Server & Pipeline on an Ubuntu compute node:

- **Default target:** `thinkpad-p53` (overridable via `target_worker` variable)
- **Install directories:** `/opt/raphael-tts` and `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from HuggingFace as ONNX)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### deploy_ai_master.yml

Deploys the AI Master service with a systemd unit file copied to the target host. This is the primary inference orchestrator that the router triage ultimately dispatches to.

### Router Triage Wiring

The triage module itself is imported by the main request handler. It reads `ROUTER_URL` from `config.py` and communicates with the local inference server via standard `urllib.request` POST to `/chat/completions`. No systemd unit is needed for triage—it runs in-process.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before generation |
| **AST** | Abstract Syntax Tree — a tree representation of source code structure used for static analysis |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference |
| **LLM** | Large Language Model — a neural network trained on text data capable of generation and reasoning |
| **venv** | Python Virtual Environment — an isolated directory tree containing a Python installation and its packages |
| **systemd** | The default init system and service manager on most Linux distributions; manages daemons via unit files |
| **Ansible** | An automation tool for configuration management and application deployment using YAML playbooks |
| **triage** | The process of quickly classifying and routing an item to the appropriate handler based on priority or type |
| **guardrail** | A constraint or rule that prevents a system from taking an unintended or unsafe action |
| **waterfall** | A sequential decision pattern where each check is evaluated in order until one matches |
| **`@mention`** | An explicit user-supplied tag (e.g., `@32b`) that overrides automatic classification |
| **CHAT tier** | The lowest-complexity routing tier

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:31 AM EST.*
