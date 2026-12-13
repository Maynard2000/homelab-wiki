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

The router also hosts speech-to-text (`STT_URL`), text-to-speech (`TTS_URL`), and a mapper service (`MAPPER_URL`), making `orin-nano` the edge gateway for voice and lightweight inference.

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K + GTX 1080 Ti (11 GB VRAM) |
| Model | Qwen2.5-Coder-7B (detected) |
| LLM port | `8080` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` (both K and V) |
| GPU layers | `99` (full offload) |
| Parallel slots | `1` |
| Flash Attention | `on` |
| Chat template | Jinja via `--chat-template-file` |
| Alias | `qwen2.5-coder-14b` |

The Ansible playbook (`tune-z170n-coder.yml`) deploys `llama-server` as a systemd service with `Restart=always` and `RestartSec=5`. The `--jinja` flag enables Jinja2 chat-template rendering, and `--cache-type-k q8_0 --cache-type-v q8_0` quantizes the KV cache to save VRAM on the 1080 Ti's limited 11 GB.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB unified) |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| LLM port | `8080` |
| Vision port | `8082` (on-demand `Qwen2.5-VL-7B`) |
| RAG port | `8002` |
| Qdrant port | `6333` |
| Context size | `24,576` tokens |
| KV cache | `q8_0` |
| Parallel slots | `1` |

The AGX Orin also runs **Qdrant** (vector DB on `:6333`) and **Raphael-RAG** (retrieval-augmented generation service on `:8002`), making it the knowledge backbone alongside inference.

---

## 3. Deployment & Wiring

### Ports at a Glance

| Host | Service | Port |
|------|---------|------|
| `orin-nano` (`192.168.1.116`) | Router / Triage | `8085` |
| `orin-nano` | STT (Whisper) | `8001` |
| `orin-nano` | TTS | `8880` |
| `orin-nano` | Mapper | `8003` |
| `maynard-Z170N` (`192.168.1.103`) | llama-server (Tier-1) | `8080` |
| `agx-orin` (`192.168.1.128`) | llama-server (Tier-2) | `8080` |
| `agx-orin` | Vision (on-demand) | `8082` |
| `agx-orin` | Raphael-RAG | `8002` |
| `agx-orin` | Qdrant | `6333` |

### Systemd & Ansible

Each `llama-server` instance runs as a **systemd service** (`llama-server.service`) managed by Ansible playbooks:

- **`tune-z170n-coder.yml`** — Deploys and tunes the Tier-1 server on the Z170N box. Uses `daemon_reload: true` and a `Restart llama-server` handler to apply config changes without manual intervention.
- **`z170n.yml`** — Broader provisioning playbook for the Z170N host.

All services use `Type=simple`, run under a templated `{{ service_user }}`, and bind to `{{ bind_host }}:{{ bind_port }}` via Jinja2 variables resolved from the Ansible inventory.

### Environment & Config

The Python `config.py` centralizes all endpoint URLs via environment variables with sensible defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1`
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1`
- `ORIN_LLM_URL` →

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:03 PM EST.*
