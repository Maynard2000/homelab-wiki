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

1. **Explicit `@mention` overrides** — `@router` or `@3b` forces CHAT; `@14b` or `@tactician` forces CODE; `@32b`, `@35b`, `@strategist`, or `@think` forces STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.
2. **Strategy keyword triggers** — Words like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, and `systemd` immediately route to STRATEGY.
3. **Short-prompt CHAT heuristic** — If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it's classified as CHAT.
4. **Tool/ops keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, and `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrails

- **Prompt truncation** — User prompts are capped at 500 characters for the LLM call to bound latency.
- **Timeout ceiling** — The `urllib` request uses a 2.5-second timeout; failures silently fall through to the keyword-based default.
- **Single-word output** — The triage system prompt instructs the model to reply with *only* one word, keeping parsing deterministic.
- **No external dependencies** — Only `json` and `urllib.request` are imported; `ROUTER_URL` is pulled from a local `config` module.

### Wiki & RAG Toolchain

The `lab-runner/tools/` directory houses modules like `_wiki_glossary.py` (recently updated) that maintain the glossary and wiki generation pipeline. These tools are invoked during CODE-tier execution and feed structured context back into subsequent prompts.

## Deployment & Wiring

### Service Deployments

Raphael's supporting services are deployed via Ansible playbooks across multiple hosts:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

### AST Mapper (`deploy_mapper.yml`)

- **Host:** `orin-nano`
- **Service user:** `raphael` (system user, no login shell)
- **Port:** `8003`
- **Install path:** `/opt/raphael-mapper`
- Creates a Python venv under the service user, installs mapper dependencies, and registers a systemd unit.

### TTS Server (`deploy_raphael_tts_ubuntu.yml`)

- **Host:** `thinkpad-p53` (configurable via `target_worker` variable)
- **User:** `maynard` (or `ansible_user`)
- **Voice model:** `en_US-amy-medium` (Piper TTS, ONNX format)
- **System deps:** `ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`
- Installs to `/opt/raphael-tts` with Piper binaries in `/opt/piper`.

### AI Master (`deploy_ai_master.yml`)

Deploys the primary AI orchestration service as a systemd unit. The playbook copies the unit file and enables the service on the target host.

### Router Triage Wiring

`router_triage.py` reads `ROUTER_URL` from `config.py` and POSTs to `{ROUTER_URL}/chat/completions`—a standard OpenAI-compatible endpoint served by the local inference stack (typically on `ai-master` or a dedicated GPU node). No reverse proxy or additional middleware is required; the triage module communicates directly with the inference server.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents/context into an LLM prompt to improve accuracy. |
| **LLM** | Large Language Model — the AI model class powering Raphael's reasoning tiers. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **Piper** | A fast, local neural TTS engine that produces speech from text using ONNX models. |
| **systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **triage** | The process of quickly classifying and routing an incoming request to the right handler (borrowed from medical emergency terminology). |
| **CHAT / CODE / STRATEGY** | Raphael's three routing tiers: casual conversation, single-task code/ops work, and complex multi-step planning respectively. |
| **guardrails** | Safety constraints that prevent runaway costs, latency spikes, or misrouted requests (e.g., prompt truncation, timeout ceilings). |
| **Ansible playbook** | A YAML file defining automated deployment tasks; Raphael uses these to provision services across homelab nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:29 PM EST.*
