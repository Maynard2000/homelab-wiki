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
| 1 | `@`-mention match | Direct tier assignment |
| 2 | Length ≥ 601 chars | `STRATEGY` |
| 3 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 4 | ≤ 4 words, no known targets | `CHAT` |
| 5 | Tool keywords (status, deploy, git…) | `CODE` |
| 6 | 3B model fallback call | Model decides |
| 7 | Default fallback | `CODE` |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` objects, allowing dynamic backend registration without code changes.

### Tier-2 Services on `agx-orin`

Per `profile_infra.yaml`, `agx-orin` runs multiple services:

| Service | Port | Unit |
|---------|------|------|
| llama-server (LLM) | `8080` | `llama-server.service` |
| raphael-rag | `8002` | `raphael-rag.service` |
| qdrant (vector DB) | `6333` | `qdrant.service` |
| Vision (on-demand) | `8082` | socket-activated |

The vision model (`Qwen2.5-VL-7B`) is socket-activated on port `8082` to conserve unified RAM when not in use.

### Tier-1 Hardware Profile

`maynard-Z170N-Gaming-5` runs an Intel i7-6700K with an NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). The detected running model is `qwen2.5-coder-7b` on port `8080`, with no drift from defined state.

## 3. Deployment & Wiring

### systemd Service Template (Tier-1)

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

Key flags explained:

- `--n-gpu-layers 99`: Offload all layers to GPU (VRAM permitting).
- `--ctx-size`: Context window (24,576 tokens per README).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: Quantized KV cache to reduce VRAM footprint.
- `-fa on`: Enable Flash Attention for faster inference.
- `--parallel 1`: Single concurrent request (avoids VRAM contention).
- `--jinja`: Use Jinja2 chat template for proper message formatting.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper service |
| `maynard-Z170N` | `8080` | llama-server (Tier-1) |
| `agx-orin` | `8080` | llama-server (Tier-2) |
| `agx-orin` | `8082` | Vision model |
| `agx-orin` | `8002` | RAG service |

### Playbook Workflow

The `z170n.yml` and `tune-z170n-coder.yml` Ansible playbooks handle deployment. They template the systemd unit file, reload the daemon, and restart the

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:13 PM EST.*
