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
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

### Additional Services on `agx-orin`

Beyond the primary inference port, `agx-orin` also hosts:

- **Vision model** (`:8082`): On-demand `Qwen2.5-VL-7B` via systemd socket activation.
- **Raphael RAG** (`:8002`): Retrieval-augmented generation service.
- **Qdrant** (`:6333`): Vector database backing the RAG pipeline.

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep strategist |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast tactician |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision inference |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model paths are also configurable:

- **Tier-0**: `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1**: `qwen2.5-coder-7b` (alias)
- **Tier-2**: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Extra LLM Nodes

The `get_extra_llm_nodes()` function reads `EXTRA_LLM_NODES` (a JSON array of `{id, url}` objects) to dynamically register additional inference backends beyond the three core tiers.

### Hardware Profiles (`profile_infra.yaml`)

Each node's defined roles, services, and loaded models are tracked. Current drift status:

| Node | Role | Drift |
|------|------|-------|
| `agx-orin` | tier-2-deep-strategist | present (unreachable) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | none |
| `orin-nano` | tier-0-router | active |

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The `z170n.yml` Ansible playbook deploys `llama-server` as a systemd service. Key flags from the playbook template:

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

**Key flags explained:**

- `--n-gpu-layers 99`: Offload all layers to GPU (full GPU inference).
- `--ctx-size 24576`: 24K token context window.
- `--cache-type-k q8_0 --cache-type-v q8_0`: Quantized KV cache to save VRAM.
- `-fa on`: Flash Attention enabled for faster inference.
- `--parallel 1`: Single concurrent request (avoids VRAM contention).
- `--jinja`: Use Jinja2 chat template for proper message formatting.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:54 PM EST.*
