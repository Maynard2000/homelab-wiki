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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `rag`, `wiki`, `service`, `gpu`, `restart`, and `inventory` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with a 2.5-second timeout and `max_tokens: 6`. The response is parsed for a tier keyword.
6. **Final fallback** — If the LLM call fails or returns no match, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Guardrail Constants

- **`TRIAGE_SYSTEM`** — The system prompt sent to the fallback model. It instructs the model to reply with *only* one word: `CHAT`, `CODE`, or `STRATEGY`.
- **`ROUTER_URL`** — Imported from `config.py`; points to the local inference endpoint (e.g., Ollama or vLLM).
- **`known_targets`** — A tuple of hostnames (`ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`) and file extensions (`.py`, `.yml`, `.md`, `.json`, `.js`, `.html`) used to distinguish meaningful short prompts from chitchat.

### Deployed Raphael Services

The registry's ecosystem includes several Ansible-managed services:

| Service | Host | Port | Install Dir |
|---------|------|------|-------------|
| Raphael AST Mapper | `orin-nano` | 8003 | `/opt/raphael-mapper` |
| Raphael TTS Server | `thinkpad-p53` | — | `/opt/raphael-tts` |
| AI Master | (per playbook) | — | systemd-managed |

## Deployment & Wiring

### Ansible Playbooks

All Raphael services are deployed via Ansible playbooks in `homelab-iac/`:

- **`deploy_mapper.yml`** — Targets `orin-nano`. Creates a system user `raphael` (nologin shell), sets up `/opt/raphael-mapper` with a Python venv, and installs the AST/Web Contract Mapper. Service runs on **port 8003** as a systemd unit named `raphael-mapper`.
- **`deploy_raphael_tts_ubuntu.yml`** — Targets `thinkpad-p53` (configurable via `target_worker`). Installs system dependencies (`ffmpeg`, `yt-dlp`, `espeak-ng`, `python3-venv`), downloads the Piper voice model (`en_US-amy-medium`) from HuggingFace, and sets up `/opt/raphael-tts` and `/opt/piper`.
- **`deploy_ai_master.yml`** — Deploys the AI Master service with a systemd unit file, ensuring it starts on boot and is managed by systemd.

### Port & Service Map

| Hostname | Role | Key Port |
|----------|------|----------|
| `orin-nano` | AST Mapper | 8003 |
| `thinkpad-p53` | TTS / Piper | varies |
| (AI Master host) | Inference / Router | per config |

### Systemd Integration

Each service follows the same pattern: a dedicated system user, a venv under `/opt/<service>`, and a systemd unit file copied into place by the playbook. The `deploy_ai_master.yml` playbook explicitly copies the unit file to the systemd directory, ensuring the inference endpoint that `router_triage.py` calls is always available.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where the model fetches relevant documents before answering, grounding responses in real data. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure, used by the mapper to analyze source files. |
| **TTS** | Text-to-Speech — converting written text into spoken audio (handled by the Piper voice engine). |
| **Piper** | A fast, local neural TTS engine that runs on edge hardware like the Jetson Nano. |
| **LLM** | Large Language Model — the AI models (3B, 14B, 32B parameters) used for inference. |
| **vLLM** | A high-performance LLM serving library; one possible backend for `ROUTER_URL`. |
| **Ollama** | A local LLM runtime that serves models via an OpenAI-compatible API. |
| **Ansible** | An automation tool for configuring and deploying software across servers using YAML playbooks. |
| **systemd** | The init system and service manager on Linux; controls how daemons start, stop, and restart. |
| **venv** | Python virtual environment — an isolated directory for Python packages, preventing dependency conflicts. |
| **Jetson Nano / AGX Orin** | NVIDIA edge-computing boards used in the homelab for local inference and services. |
| **Guardrails** | Rules and constraints that prevent misrouting or unsafe actions in the AI pipeline. |
| **Waterfall** | A

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:16 PM EST.*
