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
| 1 | `@router` / `@3b` mention | `CHAT` |
| 2 | `@14b` / `@tactician` mention | `CODE` |
| 3 | `@32b` / `@35b` / `@strategist` / `@think` / len ≥ 601 | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤ 4 words, no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | 3B model fallback call | Model decides |
| 8 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and can be overridden via `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs are also defined: `VISION_URL` (port `8082` on `agx-orin`), `STT_URL` (port `8001`), `TTS_URL` (port `8880`), `RAG_URL` (port `8002`), and `MAPPER_URL` (port `8003`).

### Hardware Profiles

From `profile_infra.yaml`, each node's defined roles and services are tracked:

- **`agx-orin`** — NVIDIA Jetson AGX Orin (32 GB unified RAM, aarch64). Roles: `tier-2-deep-strategist`, `edge-ai-worker`. Runs `llama-server` on port `8080`, `qdrant` on `6333`, and `raphael-rag` on `8002`. Vision model on port `8082` is on-demand.
- **`maynard-Z170N-Gaming-5`** — Intel i7-6700K + NVIDIA GTX 1080 Ti (11 GB VRAM, x86_64). Role: `tier-1-fast-tactician`, `bare-metal-inference`. Runs `llama-server` on port `8080` with `qwen2.5-coder-7b`.
- **`orin-nano`** — Jetson Orin Nano. Hosts the triage router on port `8085` and the 3B model.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic addition of inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service (Z170N Example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit for the Z170N inference server. Key flags:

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

Notable settings:

- **`--n-gpu-layers 99`** — offloads all layers to GPU (1080 Ti has 11 GB VRAM).
- **`--ctx-size`** — set to `24,576` tokens per the homelab-iac README.
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to conserve VRAM.
- **`-fa on`** — enables Flash Attention for faster inference.
- **`--parallel 1`** — single concurrent request to avoid VRAM pressure.
- **`Restart=always` / `RestartSec=5`** — auto-restarts on crash with a 5-second cooldown.

The playbook uses a handler (`Restart llama-server`) that triggers `daemon_reload` and `state: restarted` whenever the unit

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:32 PM EST.*
