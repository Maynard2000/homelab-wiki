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
| Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| Short prompt (≤4 words), no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model call (2.5 s timeout) | Model decides |
| Final fallback if model unreachable | `STRATEGY` if keywords match, else `CODE` |

---

## 2. Configuration & Components

### Endpoint Map (`config.py`)

All service URLs are assembled from environment variables with sensible defaults:

| Service | Default URL |
|---------|-------------|
| Router (Tier-0) | `http://orin-nano.home:8085/v1` |
| Tier-1 LLM | `http://192.168.1.103:8080/v1` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` |
| Vision (on-demand) | `http://agx-orin.home:8082/v1/chat/completions` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG | `http://agx-orin.home:8002` |
| Mapper | `http://orin-nano.home:8003` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects for additional backends.

### Model Paths

| Host | Model Identifier |
|------|-----------------|
| `orin-nano` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `z170n` | `qwen2.5-coder-7b` (alias) |
| `agx-orin` | `UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Tier-1 systemd Unit (Ansible-managed)

The `tune-z170n-coder.yml` playbook deploys a systemd service with these key flags:

```ini
ExecStart={{ llama_bin }} \
  -m {{ model_path }} \
  --host {{ bind_host }} \
  --port {{ bind_port }} \
  --n-gpu-layers 99 \
  --ctx-size {{ ctx_size }} \
  --parallel 1 \
  --jinja \
  --chat-template-file {{ template_path }} \
  --cache-type-k q8_0 \
  --cache-type-v q8_0 \
  -fa on \
  --alias qwen2.5-coder-14b
Restart=always
RestartSec=5
```

Key flags explained:

- **`--n-gpu-layers 99`** — offload all layers to GPU (GTX 1080 Ti, 11 GB VRAM).
- **`--ctx-size`** — context window (24,576 tokens per homelab-iac README).
- **`--cache-type-k/v q8_0`** — 8-bit quantized KV cache to fit within VRAM.
- **`-fa on`** — Flash Attention enabled.
- **`--parallel 1`** — single concurrent request (VRAM-constrained).
- **`--jinja` + `--chat-template-file`** — Jinja2 chat template for correct token formatting.

### Tier-2 (`agx-orin`)

Runs `Qwen2.5-32B-Instruct` (or the Qwen4-35B-A3B variant) on the Jetson AGX Orin's 32 GB unified RAM. Same flag set: 24,576 context, `q8_0` KV cache, Flash Attention, `--parallel 1`. A **vision model** (`Qwen2.5-VL-7B`) is available on-demand via systemd socket activation on port `8082`.

---

## 3. Deployment & Wiring

### Ports Summary

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `z170n` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision (on-demand) |
| `agx-orin` | `8002` | RAG service |
| `agx-orin` | `6333` | Qdrant vector DB |

### Ansible Playbooks

- **`z170n.yml`** — deploys the Tier-1 `llama-server` systemd unit on the Z170

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:57 AM EST.*
