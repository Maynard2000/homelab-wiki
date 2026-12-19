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

### Classification Heuristics

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mention | `@router`, `@3b` | `CHAT` |
| `@`-mention | `@14b`, `@tactician` | `CODE` |
| `@`-mention | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length ≥ 601 chars | Any long prompt | `STRATEGY` |
| Strategy keywords | architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, status, health, deploy, git, restart, service, gpu, log | `CODE` |
| Short + no targets | ≤ 4 words, no known hostnames or file extensions | `CHAT` |
| Fallback | 3B model single-word classification (2.5 s timeout) | `CHAT`/`CODE`/`STRATEGY` |

If the 3B fallback times out or errors, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

---

## 2. Configuration & Components

### Model Paths & Aliases (from `config.py`)

| Tier | Model Identifier | GGUF Path / Alias |
|---|---|---|
| Tier-0 | `qwen2.5-3b-instruct` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `qwen2.5-coder-7b` | `qwen2.5-coder-7b` (alias) |
| Tier-2 | `qwen4-35b-a3b-ud-iq4_xs` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Key Environment Variables

All endpoints are configurable via `.env` or environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep strategist |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast tactician |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

An `EXTRA_LLM_NODES` variable accepts a JSON array of additional `{id, url}` objects for dynamic node discovery.

### Hardware Profiles (from `profile_infra.yaml`)

| Host | CPU / SoC | GPU / Accelerator | RAM |
|---|---|---|---|
| `orin-nano` | ARM SoC | Integrated | Configured |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB) | Configured |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu | 32 GB unified |

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The `z170n.yml` Ansible playbook deploys `llama-server` as a systemd service. The unit template from `tune-z170n-coder.yml` shows the canonical configuration:

```ini
[Service]
Type=simple
User={{ service_user }}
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

[Install]
WantedBy=multi-user.target
```

Key flags explained:

- **`--n-gpu-layers 99`**: Offload all layers to GPU (99 is effectively "all").
- **`--ctx-size`**: Context window size (24,576 tokens per homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: Quantized KV cache to reduce VRAM usage.
- **`-fa on`**: Enable Flash Attention for faster inference.
- **`--parallel 1`**: Single concurrent request (avoids VRAM contention).
-

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:29 AM EST.*
