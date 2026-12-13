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
| Router port | `8085` |
| STT port | `8001` |
| TTS port | `8880` |
| Mapper port | `8003` |

The router also hosts speech-to-text (`STT_URL`) and text-to-speech (`TTS_URL`) endpoints, plus a mapper service (`MAPPER_URL`), making `orin-nano` the edge gateway for voice and routing.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| CPU | Intel i7-6700K @ 4.00 GHz |
| GPU | NVIDIA GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B |
| Port | `8080` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (K and V) |
| GPU layers | `99` (full offload) |
| Parallel slots | `1` |
| Flash Attention | `on` |
| Chat template | Jinja (`--jinja`) |

The Ansible playbook `tune-z170n-coder.yml` manages this service. The systemd unit runs `llama-server` with `--n-gpu-layers 99`, `--parallel 1`, `--jinja`, and a chat-template file. It uses `Restart=always` with a 5-second restart delay and `WantedBy=multi-user.target`.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| LLM port | `8080` |
| Vision port | `8082` (on-demand) |
| RAG port | `8002` |
| Qdrant port | `6333` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` |
| Flash Attention | enabled |
| Parallel slots | `1` |

The AGX Orin also runs **Qdrant** (vector DB on `:6333`) and **raphael-rag** (retrieval-augmented generation service on `:8002`), making it the knowledge backbone alongside inference. A vision model (`Qwen2.5-VL-7B`) is available on-demand via systemd socket activation on port `8082`.

### Triage Classification Logic

The `classify_tier()` function in `router_triage.py` applies rules in strict order:

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@router` or `@3b` mention | `CHAT` |
| 2 | `@14b` or `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or prompt ≥ 601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| 5 | ≤ 4 words with no known target | `CHAT` |
| 6 | Tool keywords (status, deploy, git, etc.) | `CODE` |
| 7 | 3B model fallback call (2.5 s timeout) | model's answer |
| 8 | Default fallback | `STRATEGY` or `CODE` |

---

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Router triage | `orin-nano` | `8085` |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 LLM | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG service | `agx-orin` | `8002` |
| Qdrant vector DB | `agx-orin` | `6333` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

All LLM endpoints expose the OpenAI-compatible `/v1/chat/completions` API.

### Environment Configuration

`config.py` centralizes all endpoint URLs via environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:35 AM EST.*
