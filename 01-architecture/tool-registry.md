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
4. **Tool/CODE keyword triggers** — Terms like `hardware`, `ram`, `status`, `health`, `deploy`, `git`, `service`, `gpu`, `rag`, `wiki`, `log`, and `restart` route to CODE.
5. **LLM fallback** — If no rule fires, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via the `ROUTER_URL` endpoint with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for a tier keyword.
6. **Final fallback** — On timeout or error, the function re-checks strategy triggers; if none match, it defaults to CODE.

### Key Configuration Values

| Setting | Value | Purpose |
|---------|-------|---------|
| `ROUTER_URL` | From `config.py` | Local inference endpoint |
| Triage model | `qwen2.5-3b-instruct` | Lightweight classifier |
| Timeout | 2.5 seconds | Keeps triage fast |
| Max tokens | 6 | Single-word response only |
| Temperature | 0.0 | Deterministic classification |

### Known Hostnames & File Extensions

The router recognizes these infrastructure targets: `ai-master`, `z170n`, `agx-orin`, `orin-nano`, `pihole`, `sandbox`, `appliance`, `worker-01`, `cluster`, `all`. File extensions `.py`, `.yml`, `.md`, `.json`, `.js`, `.html` also signal CODE-tier relevance.

## Deployment & Wiring

### Raphael Mapper Service (`deploy_mapper.yml`)

The AST Repo & Web Contract Mapper deploys to `orin-nano` on port **8003**:

| Component | Detail |
|-----------|--------|
| Host | `orin-nano` |
| Service user | `raphael` (system, nologin) |
| Install dir | `/opt/raphael-mapper` |
| Port | 8003 |
| Runtime | Python venv under service user |

The playbook creates the system user, install directory, Python virtual environment, and installs mapper dependencies.

### Raphael TTS Server (`deploy_raphael_tts_ubuntu.yml`)

The Text-to-Speech pipeline deploys to the Ubuntu compute node (default: `thinkpad-p53`):

| Component | Detail |
|-----------|--------|
| Host | `thinkpad-p53` (configurable) |
| TTS dir | `/opt/raphael-tts` |
| Piper dir | `/opt/piper` |
| Voice model | `en_US-amy-medium` |
| Dependencies | ffmpeg, yt-dlp, espeak-ng, python3-venv |

The playbook installs system packages via apt, sets up the Piper TTS engine with the Amy medium voice model (ONNX format), and configures the pipeline for audio generation.

### AI Master Deployment (`deploy_ai_master.yml`)

The core AI master service deploys with a systemd unit, ensuring the inference server starts on boot and restarts on failure. This is the endpoint that `ROUTER_URL` points to for triage classification calls.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Mapper | `orin-nano` | 8003 |
| AI Master (inference) | ai-master | (per config) |
| Raphael TTS | `thinkpad-p53` | (per config) |

All services run under dedicated system users with minimal privileges, deployed via Ansible playbooks from the `homelab-iac` repository.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the LLM prompt to ground responses in factual context. |
| **AST** | Abstract Syntax Tree — a tree representation of code structure used for static analysis and mapping. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference. |
| **LLM** | Large Language Model — a neural network trained on text data capable of generating and understanding language. |
| **systemd** | The init system and service manager on Linux; manages how daemons start, stop, and restart. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across servers. |
| **venv** | Python virtual environment — an isolated directory containing a Python installation and packages, preventing dependency conflicts. |
| **triage** | The process of quickly classifying and routing incoming requests to the appropriate handler (borrowed from medical emergency terminology). |
| **CHAT / CODE / STRATEGY** | The three routing tiers: CHAT for casual conversation, CODE for tool/script operations, STRATEGY for complex multi-step planning. |
| **`@mention`** | An explicit override syntax (e.g., `@32b`) that forces a prompt to a specific tier regardless of content analysis. |
| **temperature** | An LLM parameter controlling randomness; 0.0 means fully deterministic output. |
| **Piper** | A fast, local neural TTS engine optimized for edge deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:31 PM EST.*
