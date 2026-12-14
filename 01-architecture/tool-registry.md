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
2. **Strategy keyword triggers** — Words like *architect*, *refactor*, *surgery*, *multi-file*, *diagnose*, *root cause*, *strategy*, *design*, *ansible*, *playbook*, and *systemd* immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/CODE keyword triggers** — Terms like *hardware*, *ram*, *status*, *health*, *deploy*, *git*, *rag*, *wiki*, *restart*, *service*, *gpu*, and *inventory* route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model. It instructs the model to reply with *only* one word: `CHAT`, `CODE`, or `STRATEGY`.
- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., an Ollama or llama.cpp server).
- **Timeout** — Hard-coded at 2.5 seconds via `urllib.request.urlopen(req, timeout=2.5)`.

### Deployed Raphael Services

The registry's companion services are deployed via Ansible playbooks across the homelab:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | (systemd-managed) |

## Deployment & Wiring

### Raphael AST Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, `/usr/sbin/nologin`, no home)
- **Install directory:** `/opt/raphael-mapper` (mode `0755`)
- **Port:** `8003`
- **Steps:** Creates system user → creates install dir → sets up Python venv → installs mapper dependencies → deploys systemd unit.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (default, overridable via `target_worker` var)
- **User:** `maynard` (or `ansible_user`)
- **Install directory:** `/opt/raphael-tts`
- **Piper directory:** `/opt/piper`
- **Voice model:** `en_US-amy-medium` (downloaded from HuggingFace as ONNX)
- **System deps:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### AI Master (`deploy_ai_master.yml`)

- Deploys the primary AI orchestration service with a systemd unit file copied to the target host.

### Router Triage Wiring

`router_triage.py` is imported directly by the lab-runner pipeline. It requires:
- `config.py` in the same package, exporting `ROUTER_URL` (the local LLM inference endpoint).
- No external Python packages—only `json` and `urllib.request` from the standard library.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a structured tree representation of source code used for analysis and mapping. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM prompt to ground its answers. |
| **LLM** | Large Language Model — the AI model that generates text responses (e.g., qwen2.5, 14B-class). |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained machine learning models. |
| **venv** | Python Virtual Environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to configure or deploy software on remote hosts. |
| **Tier** | A routing classification level (CHAT, CODE, STRATEGY) that determines which model or toolchain handles a request. |
| **Guardrail** | A constraint or rule that prevents misrouting, excessive resource use, or unsafe operations. |
| **Waterfall** | A sequential decision chain where each check either resolves the classification or passes to the next. |
| **`ROUTER_URL`** | The network address of the local LLM inference server used as the triage fallback. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:01 AM EST.*
