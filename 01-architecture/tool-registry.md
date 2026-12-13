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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Default fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Principles

- **Single-word output** — The triage system prompt instructs the model to reply with *only* one word: `CHAT`, `CODE`, or `STRATEGY`.
- **No external dependencies** — Only `urllib.request` and `json` from the standard library are used.
- **Timeout discipline** — The LLM fallback call has a hard 2.5-second timeout, preventing routing stalls.
- **Graceful degradation** — Every exception path resolves to a deterministic tier rather than failing open.

## Deployment & Wiring

### Service Deployment via Ansible

Raphael components are deployed across the homelab using dedicated Ansible playbooks:

| Component | Host | Port | Install Dir |
|-----------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### Raphael AST Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Port:** `8003`
- **Install path:** `/opt/raphael-mapper`
- Creates a Python venv under the service user and installs mapper dependencies.

### Raphael TTS (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user` override)
- **Install paths:** `/opt/raphael-tts`, `/opt/piper`
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System dependencies:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`

### AI Master (`deploy_ai_master.yml`)

Deploys the AI Master service as a systemd unit, ensuring it starts on boot and is managed by the system service manager.

### Router URL Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local inference endpoint's `/chat/completions` path, following an OpenAI-compatible API format.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt context before the LLM generates a response. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Piper** | A fast, local neural TTS engine that produces speech from ONNX voice models. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and understand language. |
| **RAG Index** | The searchable vector or keyword index built from wiki pages and documents, enabling retrieval at query time. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **Graceful Degradation** | Designing a system so that when one component fails (e.g., LLM timeout), it falls back to a safe default rather than crashing. |
| **Systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible Playbook** | A YAML file defining automated tasks and configurations to apply to target hosts. |
| **Venv** | Python virtual environment — an isolated directory containing a Python installation and dependencies, preventing conflicts between projects. |
| **`@mention`** | An explicit routing override where a user prefixes a prompt with a handle (e.g., `@3b`, `@strategist`) to force a specific tier. |
| **Triage** | The process of quickly classifying an incoming request to determine which handler or model should process it. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:45 AM EST.*
