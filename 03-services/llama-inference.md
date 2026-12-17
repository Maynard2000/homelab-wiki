# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier targets a specific hardware class and reasoning depth, ensuring efficient resource utilization—low-latency responses for simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

All three servers expose the standard `/v1/chat/completions` endpoint, making them interchangeable from the caller's perspective. The router (`router_triage.py`) inspects incoming prompts and directs them to the appropriate tier.

### Triage Router (`router_triage.py`)

The triage router classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. Classification uses keyword heuristics, `@`-mention overrides, word-count thresholds, and a fallback call to the 3B model with a strict single-word system prompt.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@3b`, `@14b`, `@32b`, `@35b`, `@tactician`, `@strategist`, `@think`), keyword triggers, and character length (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate backend.

**Classification heuristics (in priority order):**

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@router` or `@3b` mention | `CHAT` |
| 2 | `@14b` or `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model single-word classification | varies |
| 8 | Default fallback | `CODE` |

### Supporting Services

The `config.py` module centralizes all endpoint URLs:

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| Router | `orin-nano` | `8085` | Tier triage |
| Tier-2 LLM | `agx-orin` | `8080` | Deep reasoning |
| Vision | `agx-orin` | `8082` | Image analysis |
| STT | `orin-nano` | `8001` | Speech-to-text |
| TTS | `orin-nano` | `8880` | Text-to-speech |
| RAG | `agx-orin` | `8002` | Retrieval-augmented gen |

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

---

## 2. Configuration & Components

### Tier-1: Z170N Coder Server

The `maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM). It serves **Qwen2.5-Coder-7B** (detected) with the Ansible playbook targeting **Qwen2.5-Coder-14B** (defined intent). The systemd unit is managed by `lab-runner/playbooks/tune-z170n-coder.yml`:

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
```

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to fit within VRAM, `-fa on` enables Flash Attention, and `--parallel 1` restricts to a single concurrent request.

### Tier-2: AGX Orin Strategist

The `agx-orin` (NVIDIA Jetson AGX Orin, 32 GB unified RAM) serves **Qwen4-35B-A3B-UD-IQ4_XS** on port `8080`. The model path is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (multi-part GGUF). It also hosts Qdrant (`:6333`) and the RAG service (`:8002`).

### Tier-0: Orin Nano Router

The `orin-nano` runs the 3B triage model and the `router_triage.py` script on port `8085`. It also hosts STT (`:8001`), TTS (`:8880`), and the mapper service (`:8003`).

### Model Identifiers

| Tier | Config Key | Default Value |
|------|-----------|---------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

---

## 3. Deployment & Wiring

### Ports Summary

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT |
| `orin-nano` | `8880` | TTS |
| `z170n` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision (on-demand) |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:42 AM EST.*
