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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `restart`, `service`, `gpu`, and `inventory` route to CODE.
5. **LLM fallback** — If none of the above match, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns nothing parseable, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrails

- **Prompt truncation** — User prompts are capped at 500 characters for the LLM call to bound latency and token cost.
- **Deterministic inference** — `temperature: 0.0` ensures reproducible classifications.
- **Timeout ceiling** — The `urllib.request.urlopen` call uses a 2.5-second timeout; any exception falls through to the keyword-based final fallback.
- **Single-word output** — The system prompt instructs the model to reply with *only* one word (`CHAT`, `CODE`, or `STRATEGY`), minimizing parsing ambiguity.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper (`raphael-mapper`) | `orin-nano` | 8003 |
| Raphael TTS Server (`raphael-tts`) | `thinkpad-p53` | — |
| AI Master (systemd unit) | per playbook | — |

## Deployment & Wiring

### Playbooks

Deployment is managed through Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and installs the AST repo & web contract mapper. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`, `curl`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service and installs its systemd unit file.

### Ports & Endpoints

| Component | Port | Protocol |
|-----------|------|----------|
| Raphael AST Mapper | 8003 | HTTP |
| Router LLM endpoint | via `ROUTER_URL` | HTTP (OpenAI-compat) |

### Systemd & Service Management

Each Raphael service is managed as a systemd unit. The `deploy_ai_master.yml` playbook copies the unit file to the appropriate systemd path. Services run under dedicated system users (`raphael` for the mapper) with restricted permissions.

### Configuration Dependencies

- `ROUTER_URL` — Imported from `config.py`; points to the local inference endpoint serving `qwen2.5-3b-instruct`.
- `target_worker` — Ansible variable allowing TTS deployment to target hosts other than the default `thinkpad-p53`.
- `onnx_url_b64` / `json_url_b64` — Base64-encoded Hugging Face URLs for the Piper voice model and its config.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into an LLM prompt to ground its answers. |
| **AST** | Abstract Syntax Tree — a tree representation of the syntactic structure of source code, used for static analysis. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, classify, and reason about language. |
| **RAG Index** | The searchable vector store built from wiki pages and documents, enabling semantic retrieval. |
| **Guardrails** | Constraints and fallback logic that prevent a system from behaving unpredictably (e.g., timeouts, truncation, deterministic settings). |
| **Waterfall** | A sequential decision pattern where each check is tried in order; the first match wins. |
| **`temperature: 0.0`** | An LLM inference parameter that eliminates randomness, producing the most likely (deterministic) output every time. |
| **`max_tokens`** | Limits how many tokens the model may generate in a single response, bounding cost and latency. |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment. |
| **systemd** | The init system and service manager on modern Linux; manages unit files that define how daemons start, stop, and restart. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks to configure or deploy software on target hosts. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:51 AM EST.*
