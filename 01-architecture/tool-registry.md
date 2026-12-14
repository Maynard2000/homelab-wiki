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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `restart`, `service`, `gpu`, `rag`, `wiki`, `log`, and `inventory` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On any exception or unparseable response, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrails

- **Token cap** — `max_tokens: 6` on the triage call prevents runaway generation.
- **Timeout** — 2.5-second hard timeout on the inference request.
- **Deterministic temperature** — `temperature: 0.0` ensures reproducible classifications.
- **Input truncation** — Prompts are capped at 500 characters for the LLM call to bound latency.
- **Fail-safe default** — Exceptions never crash the pipeline; they fall through to STRATEGY or CODE.

### Deployed Raphael Services

| Service | Host | Port |
|---------|------|------|
| Raphael AST Mapper (`raphael-mapper`) | `orin-nano` | 8003 |
| Raphael TTS (`raphael-tts`) | `thinkpad-p53` | — |
| AI Master | (systemd-managed) | — |

## Deployment & Wiring

### Ansible Playbooks

Deployment is fully automated via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper`, provisions a Python venv, and installs the mapper package. Service runs on port **8003**.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), sets up `/opt/raphael-tts` and `/opt/piper`, and downloads the `en_US-amy-medium` Piper voice model from Hugging Face.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file.

### Systemd Integration

Each Raphael service runs as a dedicated systemd unit under the `raphael` user. The AI Master playbook copies the unit file to the appropriate systemd path and enables the service. The mapper service on `orin-nano` follows the same pattern—system user, venv, and systemd-managed process on port 8003.

### Network & Ports

- **Port 8003** — Raphael AST Repo & Web Contract Mapper on `orin-nano`.
- **ROUTER_URL** — Configured in `config.py`; points to the local inference endpoint serving `qwen2.5-3b-instruct` for triage classification.

### Key File Paths

| Path | Purpose |
|------|---------|
| `/opt/raphael-mapper` | AST mapper install dir |
| `/opt/raphael-tts` | TTS server install dir |
| `/opt/piper` | Piper voice engine |
| `router_triage.py` | Core triage classifier |
| `config.py` | `ROUTER_URL` and endpoint config |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **RAG** — Retrieval-Augmented Generation. A technique where relevant documents are fetched and injected into the prompt context before the LLM generates a response, improving factual accuracy.
- **TTS** — Text-to-Speech. Converting written text into spoken audio. The Raphael TTS service uses the Piper engine with the `en_US-amy-medium` voice model.
- **AST** — Abstract Syntax Tree. A tree representation of the syntactic structure of source code, used by the Raphael AST Mapper to analyze and navigate codebases.
- **LLM** — Large Language Model. A neural network trained on massive text corpora to generate and understand human language (e.g., `qwen2.5-3b-instruct`).
- **venv** — Python Virtual Environment. An isolated Python installation that prevents dependency conflicts between projects.
- **systemd** — The init system and service manager on most modern Linux distributions. Manages starting, stopping, and monitoring of long-running services.
- **Ansible** — An automation tool for configuring and deploying software across multiple machines using YAML-based playbooks.
- **CHAT / CODE / STRATEGY** — The three routing tiers. CHAT handles casual conversation, CODE handles single-file or tool-based tasks, STRATEGY handles complex multi-file or architectural work.
- **`@mention`** — An explicit override syntax (e.g., `@32b`, `@tactician`) that forces a prompt into a specific tier regardless of content analysis.
- **`ROUTER_URL`** — The base URL of the local inference endpoint used by the triage classifier to call the fallback LLM.
- **Piper** — A fast, local neural TTS engine optimized for edge devices, used here for

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:52 AM EST.*
