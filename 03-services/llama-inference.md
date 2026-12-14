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
| Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| Short prompt (≤4 words), no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu, etc.) | `CODE` |
| Fallback: 3B model classification call | Model decides |
| Default if all else fails | `CODE` |

## 2. Configuration & Components

### Endpoint URLs (`config.py`)

All service endpoints are resolved via environment variables with sensible defaults:

| Service | Default URL |
|---------|-------------|
| Router (Tier-0) | `http://orin-nano.home:8085/v1` |
| Tier-1 LLM | `http://192.168.1.103:8080/v1` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` |
| Vision (on-demand) | `http://agx-orin.home:8082/v1/chat/completions` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG | `http://agx-orin.home:8002` |

Additional nodes can be injected at runtime via the `EXTRA_LLM_NODES` env var (JSON array of `{id, url}` objects).

### Model Paths

| Host | Model Identifier |
|------|-----------------|
| `orin-nano` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `z170n` | `qwen2.5-coder-7b` (alias) |
| `agx-orin` | `UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Tier-2 (agx-orin) Services

Per `profile_infra.yaml`, `agx-orin` runs:

- **llama-server** on port `8080` — Qwen4-35B-A3B (24,576 ctx, `q8_0` KV cache, Flash Attention, `--parallel 1`)
- **raphael-rag** on port `8002` — vector search backend
- **qdrant** on port `6333` — vector database
- **Vision model** on port `8082` — on-demand `Qwen2.5-VL-7B` via systemd socket activation

### Tier-1 (z170n) Hardware

Intel i7-6700K with NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-14B-Instruct` at 24,576 context with `q8_0` KV cache for rapid coding, tool-calling loops, log compression, and scouting code slices.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Playbook)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--jinja` enables Jinja2 chat templates, `-fa on` enables Flash Attention, and `--cache-type-k/v q8_0` quantizes KV cache to save VRAM.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `z170n` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision (on-demand) |
| `agx-orin` | `8002` | RAG service |
| `agx-orin` | `6333` | Qdrant vector DB |

### Playbooks & Automation

- **`z170n.yml`** — Deploys and configures the Tier-1 llama-server on the Z17

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:28 PM EST.*
