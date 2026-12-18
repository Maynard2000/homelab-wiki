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

If the 3B model call times out or fails, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

---

## 2. Configuration & Components

### Service Configuration

Each tier runs `llama-server` as a systemd service. The Z170N playbook (`z170n.yml`) and tune playbook (`tune-z170n-coder.yml`) define the canonical service unit:

```ini
[Service]
Type=simple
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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrency to one request at a time.

### Model Paths & URLs (`config.py`)

| Component | Env Variable | Default |
|-----------|-------------|---------|
| Tier-0 model | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 model | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 model | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Router URL | `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| Tier-2 LLM URL | `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| Tier-1 LLM URL | `Z170N_LLM_URL` | `http://z170n.home` |
| Vision URL | `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` |

All URLs are overridable via `.env` file loaded from `BASE_DIR`. The `get_extra_llm_nodes()` function parses `EXTRA_LLM_NODES` (a JSON array of `{id, url}` objects) for dynamic node discovery.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node:

- **`agx-orin`**: Role `tier-2-deep-strategist`. Services: `llama-server` (`:8080`), `raphael-rag` (`:8002`), `qdrant` (`:6333`). Future: vision inference, ML offload. Currently detected as **unreachable** (drift present).
- **`maynard-Z170N-Gaming-5`**: Role `tier-1-fast-tactician`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Detected running `qwen2.5-coder-7b` on `:8080`. No drift.
- **`orin-nano`**: Registered, hosts the router and triage model.

---

## 3. Deployment & Wiring

### Ports

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision (on-demand) |
| `agx-orin` | `8002` | Raphael RAG |
| `agx-orin` | `6333

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:41 PM EST.*
