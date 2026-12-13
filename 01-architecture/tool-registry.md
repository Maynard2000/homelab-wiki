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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt is sent to `qwen2.5-3b-instruct` via the local inference endpoint (`ROUTER_URL`) with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no usable result, the function re-checks strategy triggers and defaults to CODE.

### Guardrails

- **Prompt truncation** — Only the first 500 characters of the prompt are sent to the fallback LLM, bounding token usage.
- **Deterministic temperature** — The fallback call uses `temperature: 0.0` to ensure reproducible classifications.
- **Single-word output** — The system prompt instructs the model to reply with *only* one word (`CHAT`, `CODE`, or `STRATEGY`), minimizing parsing ambiguity.
- **Graceful degradation** — All network calls are wrapped in `try/except`; any failure silently falls through to the keyword-based default rather than crashing.

### Deployed Raphael Services

The registry's companion services are deployed via Ansible playbooks across the homelab:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | (systemd-managed) |

## Deployment & Wiring

### Ports & Endpoints

- **Router inference endpoint** — Configured via `ROUTER_URL` in `config.py`; points to the local OpenAI-compatible `/chat/completions` endpoint served by `qwen2.5-3b-instruct`.
- **Raphael AST Mapper** — Listens on port **8003** on `orin-nano`, deployed by `deploy_mapper.yml`.

### Systemd & Service Accounts

Each Raphael service runs under a dedicated system user with `/usr/sbin/nologin` shell and no home directory. The `deploy_mapper.yml` playbook creates the user, sets up a Python virtual environment at `/opt/raphael-mapper/venv`, and installs dependencies. The AI Master playbook (`deploy_ai_master.yml`) deploys a systemd unit file for persistent operation.

### Ansible Playbooks

| Playbook | Target Host | Purpose |
|----------|-------------|---------|
| `deploy_mapper.yml` | `orin-nano` | AST repo & web contract mapper |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (default) | TTS server with Piper voice model |
| `deploy_ai_master.yml` | (configurable) | AI Master systemd service |

The TTS playbook installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`) and downloads the `en_US-amy-medium` Piper voice model from Hugging Face. The target worker is parameterized via `target_worker` with a default fallback to `thinkpad-p53`.

### Periodic Review

The registry is subject to periodic review cycles to ensure trigger keywords, tier definitions, and model mappings remain aligned with evolving homelab capabilities. Stale entries are pruned, and new tool triggers are added as services come online.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **RAG** | Retrieval-Augmented Generation — a technique where a model fetches relevant documents before answering, grounding its response in real data. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and understand language. |
| **JSON** | JavaScript Object Notation — a lightweight, text-based format for structured data exchange. |
| **API** | Application Programming Interface — a defined way for software components to communicate. |
| **TTL** | Time to Live — how long a cached or routed item remains valid before expiry. |
| **Triage** | Rapid classification of an input to determine the appropriate processing path, borrowed from medical emergency terminology. |
| **Guardrail** | A constraint or safety check that prevents a system from taking unintended or unsafe actions. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages daemons and their lifecycle. |
| **Ansible** | An open-source automation tool that provisions and configures systems using declarative YAML playbooks. |
| **Piper** | A fast, local neural TTS engine optimized for edge hardware, used here for voice generation. |
| **`@mention`** | A user-typed prefix (e.g., `@32b`) that explicitly overrides automatic routing and forces a specific

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:32 PM EST.*
