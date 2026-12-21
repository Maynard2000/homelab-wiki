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

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are managed through `config.py` with `.env` overrides:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service endpoints on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). The `agx-orin` node also runs a vision endpoint (`:8082`) and RAG service (`:8002`).

### Hardware Profiles

**Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K @ 4.00 GHz with NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-7B` with `--n-gpu-layers 99` (full offload), `--ctx-size 24576`, `q8_0` KV cache quantization, Flash Attention enabled, and `--parallel 1`. The Ansible playbook (`tune-z170n-coder.yml`) also supports a `Qwen2.5-Coder-14B` variant with identical flags.

**Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin Developer Kit with 32 GB unified RAM on aarch64. Runs `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts model with 3B active parameters) with `q8_0` KV cache, Flash Attention, and `--parallel 1`. Also hosts Qdrant vector DB (`:6333`) and the RAG service (`:8002`).

**Tier-0 (`orin-nano`):** Jetson-class edge device running the 3B triage model and the router service. Also provides STT, TTS, and mapper endpoints.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic registration of additional inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service Unit

Each tier runs as a systemd service (`llama-server.service`). The Ansible playbook template (`tune-z170n-coder.yml`) generates the unit file:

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

Key flags: `--jinja` enables Jinja2 chat templates, `--cache-type-k/v q8_0` quantizes KV cache to save VRAM, and `-fa on` enables Flash Attention for faster inference.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `z170n` | `8080` | Tier-1 llama-server

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:28 PM EST.*
