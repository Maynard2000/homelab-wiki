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
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, or `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to CHAT.
4. **Tool/CODE keyword triggers** — Terms such as `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `rag`, `wiki`, `log`, or `inventory` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the local OpenAI-compatible endpoint (`ROUTER_URL/chat/completions`) with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or exception, the strategy keyword list is re-checked; if nothing matches, the prompt defaults to CODE.

### Guardrails

- **No external API calls** — Triage uses only `urllib.request` against the local inference server.
- **Deterministic temperature** — The fallback LLM call uses `temperature: 0.0` to eliminate randomness.
- **Hard timeout** — The HTTP request to the triage model has a 2.5-second timeout, preventing pipeline stalls.
- **Single-word output** — The system prompt instructs the model to reply with only one word, keeping parsing trivial.

## Deployment & Wiring

### Hosts & Services

| Host | Service | Port |
|------|---------|------|
| `orin-nano` | raphael-mapper | 8003 |
| `thinkpad-p53` | raphael-tts | (default) |

### Playbooks

- **`deploy_mapper.yml`** — Deploys the Raphael AST Repo & Web Contract Mapper on `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs mapper dependencies. Runs under `become: true` with service port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Deploys the Raphael TTS Server & Pipeline on a target worker (default: `thinkpad-p53`). Installs system packages (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model via base64-encoded Hugging Face URLs.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file copied to the target host.

### Systemd & Ports

The mapper service runs as user `raphael` on port **8003**. The TTS pipeline installs on the compute node and exposes its service via systemd. The AI Master playbook provisions its own systemd unit. All deployments use Ansible `become: true` for privilege escalation and follow a consistent pattern: system user → directory → venv → dependencies → systemd unit.

### Router URL Configuration

The `ROUTER_URL` is imported from `config.py` and points to the local OpenAI-compatible inference endpoint. The triage module constructs a `/chat/completions` POST request against this base URL, making it compatible with any local model server (e.g., Ollama, vLLM, or llama.cpp server) that exposes the standard API.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to ground its responses in factual, up-to-date data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **LLM** | Large Language Model — the AI model class powering chat, code, and strategy tiers. |
| **venv** | Python Virtual Environment — an isolated Python installation preventing dependency conflicts. |
| **systemd** | The init system and service manager on modern Linux; controls how daemons start, stop, and restart. |
| **Ansible playbook** | A YAML file defining automated deployment tasks and configurations. |
| **`become: true`** | Ansible directive to run tasks with elevated (root/sudo) privileges. |
| **`@mention`** | A user-typed tag (e.g., `@32b`) that overrides automatic routing and forces a specific tier. |
| **Waterfall** | A sequential decision pattern where each check is evaluated in order; the first match wins. |
| **`temperature: 0.0`** | An LLM parameter that eliminates randomness, producing deterministic outputs. |
| **Piper** | A fast, local neural TTS engine used for voice generation in the homelab. |
| **`urllib.request`** | Python's built-in HTTP library — used here to avoid external dependencies for triage calls. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:12 PM EST.*
