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

| Priority | Trigger | Result |
|----------|---------|--------|
| 1 | `@router`, `@3b` | `CHAT` |
| 2 | `@14b`, `@tactician` | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, len ≥ 601 | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤ 4 words, no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` with `.env` overrides:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service URLs (vision, STT, TTS, RAG) are also defined in `config.py` for downstream consumers.

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `orin-nano` | ARM SoC (Jetson Nano class) | Integrated nvgpu |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB) |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu (32 GB unified) |

### Extra LLM Nodes

`config.py` exposes `get_extra_llm_nodes()` which parses the `EXTRA_LLM_NODES` environment variable as a JSON array of `{id, url}` objects, allowing dynamic registration of additional inference endpoints without code changes.

## 3. Deployment & Wiring

### Ports & Service Map

| Host | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Triage Router | `8085` | — |
| `orin-nano` | STT (Whisper) | `8001` | — |
| `orin-nano` | TTS | `8880` | — |
| `orin-nano` | Mapper | `8003` | — |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | llama-server | `8080` | `llama-server.service` |
| `agx-orin` | Vision (on-demand) | `8082` | socket-activated |
| `agx-orin` | Raphael RAG | `8002` | `raphael-rag.service` |
| `agx-orin` | Qdrant | `6333` | `qdrant.service` |

### systemd Unit (Z170N Example)

The Ansible playbook `tune-z170n-coder.yml` deploys the Tier-1 llama-server with these key flags:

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

- `--n-gpu-layers 99`: offload all layers to GPU (full VRAM inference).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: quantized KV cache to reduce VRAM pressure.
- `-fa on`: enable Flash Attention for faster attention computation.
- `--parallel 1`: single-slot inference (no concurrent requests on this tier).
- `--jinja`: use Jinja2 chat template for proper message formatting.

The playbook uses a `notify` handler to trigger `daemon_reload` and restart the service after template changes.

### Playbook Structure

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:07 AM EST.*
