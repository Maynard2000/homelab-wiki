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

| Trigger | Result |
|---------|--------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think`, ≥601 chars | STRATEGY |
| Keywords: architect, refactor, playbook, systemd… | STRATEGY |
| Keywords: hardware, status, deploy, git, gpu… | CODE |
| ≤4 words, no known targets | CHAT |
| Fallback (3B model call) | CHAT/CODE/STRATEGY |

If the 3B model call times out or fails, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Infrastructure Profile (`profile_infra.yaml`)

The infrastructure profile tracks defined vs. detected state for each node, including drift detection. Key services per node:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (triage service) |

The profile also tracks **future** services (e.g., vision-model on `agx-orin` port 8082, on-demand) and reports drift when detected state diverges from defined intent.

---

## 3. Deployment & Wiring

### systemd Service Template (Tier-1: Z170N)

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

- `--n-gpu-layers 99`: Offload all layers to GPU (GTX 1080 Ti, 11 GB VRAM).
- `--ctx-size`: Context window (24,576 tokens per homelab-iac README).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: Quantized KV cache to fit within VRAM.
- `-fa on`: Flash Attention enabled for faster inference.
- `--parallel 1`: Single concurrent request (VRAM-constrained).
- `--jinja`: Use Jinja chat template for proper formatting.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | 8085 | Triage router |
| `orin-nano` | 8001 | STT (speech-to-text) |
| `orin-nano` | 8880 | TTS (text-to-speech) |
| `maynard-Z170N-Gaming-5` | 8080 | Tier-1 llama

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:21 PM EST.*
