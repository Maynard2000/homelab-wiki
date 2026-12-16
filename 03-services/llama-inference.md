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

| Check | Result |
|-------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or len ≥ 601 | `STRATEGY` |
| Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| ≤ 4 words and no known targets | `CHAT` |
| Tool keywords (status, deploy, git, gpu…) | `CODE` |
| Fallback: 3B model classification call | Model decides |
| Default on timeout/failure | `CODE` |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects for additional backends beyond the core three.

### Hardware Profiles (`profile_infra.yaml`)

Each node is tracked with defined vs. detected state for drift monitoring:

| Node | Hardware | Accelerator |
|------|----------|-------------|
| `agx-orin` | Jetson AGX Orin (aarch64) | Orin nvgpu, 32 GB unified |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K (x86_64) | GTX 1080 Ti (11 GB VRAM) |
| `orin-nano` | Jetson Orin Nano (aarch64) | Integrated GPU |

The profile tracks `loaded_models` per node—currently `agx-orin` shows `:8080 → Qwen4-35B-A3B-UD-IQ4_XS` and `maynard-Z170N-Gaming-5` shows `:8080 → qwen2.5-coder-7b`. Drift is flagged when detected state diverges from defined state (e.g., `agx-orin` currently shows `drift: present` with status `unreachable`).

## 3. Deployment & Wiring

### systemd Service (Tier-1 example: `z170n.yml` playbook)

The Ansible playbook `tune-z170n-coder.yml` manages the llama-server systemd unit:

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
```

Key flags:

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size 24576` — 24K context window
- `--cache-type-k q8_0 --cache-type-v q8_0` — quantized KV cache to save VRAM
- `-fa on` — Flash Attention enabled
- `--parallel 1` — single concurrent request (avoids VRAM contention)
- `--jinja` — use Jinja chat template from file

The playbook includes a handler that runs `daemon_reload` and restarts the service on config changes.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 (3B router) | `orin-nano` | `8085` |
| Tier-1 (Coder) | `maynard-Z170N-Gaming-5` | `

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:18 PM EST.*
