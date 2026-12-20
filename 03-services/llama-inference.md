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

| Signal | Result |
|--------|--------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think`, ≥601 chars | STRATEGY |
| Strategy keywords (architect, refactor, ansible…) | STRATEGY |
| Tool keywords (status, deploy, git, gpu…) | CODE |
| ≤4 words, no known targets | CHAT |
| Fallback (3B model call) | Model decides |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

### Hardware Profiles

- **Tier-0 (`orin-nano`):** NVIDIA Jetson Orin Nano—low-power edge device running the 3B triage model and the router service.
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K + NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-7B` with `--n-gpu-layers 99` for full GPU offload.
- **Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin (32 GB unified RAM). Runs `Qwen4-35B-A3B-UD-IQ4_XS`—a Mixture-of-Experts model with only 3B active parameters, enabling deep reasoning within unified memory constraints.

### Additional Services on Tier-2

The `agx-orin` node also hosts:
- **Qdrant** (`:6333`) — vector database for RAG retrieval.
- **Raphael-RAG** (`:8002`) — retrieval-augmented generation service.
- **Vision model** (`:8082`) — on-demand `Qwen2.5-VL-7B` via systemd socket activation.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit for the Tier-1 server:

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
- `--n-gpu-layers 99`: offload all layers to GPU.
- `--ctx-size`: context window (24,576 tokens per homelab-iac README).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: quantized KV cache to reduce VRAM usage.
- `-fa on`: Flash Attention enabled.
- `--parallel 1`: single concurrent request (avoids VRAM contention).
- `--jinja` + `--chat-template-file`: Jinja2-based chat template for proper token formatting.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper service |
| `maynard-Z170N` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `6333` | Qdrant vector DB |
| `agx-orin` | `8002` |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:13 PM EST.*
