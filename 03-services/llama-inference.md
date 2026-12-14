# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier targets a specific hardware class and reasoning depth, ensuring efficient resource utilization—low-latency responses for simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

### Triage Router (`router_triage.py`)

The triage router classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. Classification uses keyword heuristics, `@`-mention overrides, word-count thresholds, and a fallback call to the 3B model with a strict single-word system prompt.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate `llama-server` endpoint.

**Classification heuristics (priority order):**

| Rule | Result |
|------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| Short prompt (≤4 words), no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model call (2.5 s timeout) | Model decides |
| Timeout/failure fallback | `STRATEGY` if triggers, else `CODE` |

## 2. Configuration & Components

### `config.py` — Central Endpoint Registry

All service URLs and model paths are defined in `config.py` and overridable via `.env`:

| Variable | Default Value |
|----------|---------------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |
| `RAG_URL` | `http://agx-orin.home:8002` |
| `MAPPER_URL` | `http://orin-nano.home:8003` |

Model identifiers reported by each server:

| Host | `config.py` Key | Model Identifier |
|------|-----------------|------------------|
| `orin-nano` | `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf |
| `maynard-Z170N-Gaming-5` | `Z170N_MODEL` | qwen2.5-coder-7b |
| `agx-orin` | `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (GGUF split) |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for additional inference endpoints beyond the three tiers.

### Hardware & Model Details

- **Tier-0 (`orin-nano`):** Jetson-class edge device. Runs the 3B triage model plus STT (port `8001`), TTS (port `8880`), and a mapper service (port `8003`).
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K + NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `qwen2.5-coder-7b` on port `8080`. The Ansible playbook (`tune-z170n-coder.yml`) also provisions a `Qwen2.5-Coder-14B` variant with `--n-gpu-layers 99`, `--ctx-size 24576`, `q8_0` KV cache, Flash Attention (`-fa on`), `--parallel 1`, and a Jinja chat template.
- **Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin (32 GB unified RAM). Runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with `24,576` context, `q8_0` KV cache, Flash Attention, and `--parallel 1`. Also hosts Qdrant (port `6333`), RAG service (port `8002`), and an on-demand vision model (`Qwen2.5-VL-7B`, port `8082`).

### `profile_infra.yaml` — Drift Detection

The infrastructure profile tracks each node's **defined** (operator intent), **detected** (machine-observed), and **future** (planned) states. Drift is flagged when detected state diverges from defined state. For example, `agx-orin` currently shows `drift: present` (status `defined: active` but `detected: unreachable`), while `maynard-Z170N-Gaming-5` shows `drift: none`.

## 3. Deployment & Wiring

### Ports Summary

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | llama-server (Tier-1) |
| `agx-orin` | `8080` | llama-server (Tier-2) |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:12 AM EST.*
