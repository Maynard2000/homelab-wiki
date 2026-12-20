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
| `@`-mentions | `@router`, `@3b` | `CHAT` |
| `@`-mentions | `@14b`, `@tactician` | `CODE` |
| `@`-mentions | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length ≥ 601 chars | any prompt | `STRATEGY` |
| Strategy keywords | architect, refactor, surgery, multi-file, diagnose, root cause, ansible, playbook, systemd | `STRATEGY` |
| Tool keywords | hardware, ram, status, health, deploy, git, service, gpu, log, restart | `CODE` |
| Short + no targets | ≤4 words, no known hostnames/extensions | `CHAT` |
| Fallback | 3B model call (2.5s timeout) | model decides |

If the 3B model call fails or times out, the router falls back to keyword matching; the default is `STRATEGY` if strategy triggers are present, otherwise `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py` with `.env` overrides:

| Variable | Default Value |
|---|---|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |

The `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects, allowing dynamic addition of inference backends without code changes.

### Hardware Profiles

**Tier-0 — `orin-nano`:** Jetson-class edge device running the 3B triage model. Also hosts STT (`:8001`), TTS (`:8880`), and the mapper service (`:8003`).

**Tier-1 — `maynard-Z170N-Gaming-5`:** Intel i7-6700K with NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-7B` on port `8080` with `--n-gpu-layers 99` (full GPU offload). The `homelab-iac` README also references a `Qwen2.5-Coder-14B-Instruct` variant at 24,576 context with `q8_0` KV cache for heavier coding tasks.

**Tier-2 — `agx-orin`:** NVIDIA Jetson AGX Orin (32 GB unified RAM, aarch64). Runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with 24,576 context, `q8_0` KV cache, Flash Attention, and `--parallel 1`. Also hosts Qdrant (`:6333`), Raphael RAG (`:8002`), and an on-demand vision model (`:8082`).

### llama-server systemd Unit (Z170N Example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd service with these key flags:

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

- `--n-gpu-layers 99`: Offload all layers to GPU (99 is effectively "all").
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: Quantize KV cache to 8-bit for memory savings.
- `-fa on`: Enable Flash Attention for faster inference.
- `--jinja` + `--chat-template-file`: Use Jinja2 chat templates for proper message formatting.
- `--parallel 1`: Single concurrent request (avoids VRAM contention on limited hardware).

## 3. Deployment & Wiring

### Port Map

| Service | Host | Port |
|---|---|---|
| Triage Router | `orin-nano` | `8085` |
| Tier

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:14 PM EST.*
