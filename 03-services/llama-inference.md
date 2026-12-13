# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier matches a hardware class to a reasoning depth, so routine chat never burns GPU time that complex architecture work needs.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

A lightweight **triage router** (`router_triage.py`) classifies every incoming prompt into one of three buckets — `CHAT`, `CODE`, or `STRATEGY` — using keyword heuristics first, then a fast 3B model call (2.5 s timeout) as fallback. The classification result determines which backend handles the request.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count.
3. Ambiguous prompts are sent to the 3B model with a strict system prompt that demands a single-word answer.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) is returned to the caller, which then forwards the full request to the appropriate `llama-server` endpoint.

This design keeps latency low for simple queries while reserving the AGX Orin's 32 GB unified memory for tasks that genuinely need deep reasoning.

---

## 2. Configuration & Components

### Tier-0: Router / Triage (`orin-nano`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson Orin Nano |
| Model | Qwen2.5-3B-Instruct-Q4_K_M.gguf |
| Model path | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| API port | `8085` |
| Router URL | `http://192.168.1.116:8085/v1` |

The router also hosts adjacent services: STT on port `8001`, TTS on port `8880`, and a mapper service on port `8003`.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B (detected) |
| API port | `8080` |
| LLM URL | `http://192.168.1.103:8080/v1` |
| GPU layers | `--n-gpu-layers 99` (full offload) |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (both K and V) |
| Flash Attention | `-fa on` |
| Parallel slots | `--parallel 1` |
| Chat template | Jinja via `--jinja --chat-template-file` |
| Alias | `qwen2.5-coder-14b` (systemd unit alias) |

> **Note:** The Ansible playbook (`tune-z170n-coder.yml`) references a 14B model variant (`Qwen2.5-Coder-14B-Instruct`) in its alias and README, while `profile_infra.yaml` detects the 7B model currently loaded. The playbook template is model-agnostic via `{{ model_path }}`, so the same unit serves whichever GGUF is deployed.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified RAM) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| API port | `8080` |
| LLM URL | `http://192.168.1.128:8080/v1` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` |
| Flash Attention | Enabled |
| Parallel slots | `--parallel 1` |

The AGX Orin also runs **Qdrant** (vector DB, port `6333`), **Raphael-RAG** (port `8002`), and an on-demand **Vision** service (`Qwen2.5-VL-7B`, port `8082`) via systemd socket activation.

### Triage Classification Logic

`classify_tier()` in `router_triage.py` applies rules in strict order:

1. **Explicit mentions** — `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
2. **Length override** — prompts ≥ 601 characters auto-escalate to STRATEGY.
3. **Strategy keywords** — `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
4. **Short-prompt heuristic** — ≤ 4 words with no known target → CHAT.
5. **Tool keywords** — `hardware`, `status`, `health`, `deploy`, `git`, `restart`, `rag`, `wiki`, etc. → CODE.
6. **3B model fallback** — sends the first 500 chars to the Tier-0 model with `max_tokens: 6`, `temperature: 0.0`, and a 2.5 s timeout.
7. **Default** — falls back to STRATEGY if strategy keywords match, otherwise CODE.

---

## 3. Deployment & Wiring

### Ports at a Glance

| Host | Service | Port |
|------|---------|------|
| `orin-nano` (`192.168.1.116`) | Triage router | `8085` |
| `orin-nano` | STT | `8001` |
| `orin-nano` | TTS | `8880` |
| `orin-nano` | Mapper | `8003` |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | llama-server (Tier-1) | `8080` |
| `agx-orin` (`192.168.1.128`) | llama-server (Tier-2) | `8080` |
| `agx-orin` | Qdrant |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:13 AM EST.*
