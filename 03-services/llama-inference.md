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

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `LLM_MODEL` | `qwen2.5-coder-14b` | Default model alias |

Additional service URLs include `STT_URL` (speech-to-text, port `8001`), `TTS_URL` (text-to-speech, port `8880`), `RAG_URL` (port `8002`), and `MAPPER_URL` (port `8003`), all on `orin-nano` unless noted.

### Model Paths

| Host | Model File |
|------|-----------|
| `orin-nano` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `z170n` | `qwen2.5-coder-7b` (alias) |
| `agx-orin` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Infrastructure Profile (`profile_infra.yaml`)

The infrastructure profile tracks each node's defined roles, services, and drift status:

- **`agx-orin`**: Roles `tier-2-deep-strategist`, `edge-ai-worker`. Services: `llama-server` (`:8080`), `raphael-rag` (`:8002`), `qdrant` (`:6333`). Future: vision inference, ML offload.
- **`maynard-Z170N-Gaming-5`**: Roles `tier-1-fast-tactician`, `bare-metal-inference`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Service: `llama-server` (`:8080`).
- **`orin-nano`**: Registered, hosts the router and auxiliary AI services.

## 3. Deployment & Wiring

### systemd Service (Z170N Example)

The `tune-z170n-coder.yml` Ansible playbook deploys `llama-server` as a systemd service with these key flags:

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

- `--n-gpu-layers 99`: Offload all layers to GPU (VRAM permitting).
- `--ctx-size`: Context window (24,576 tokens per homelab-iac README).
- `--cache-type-k/v q8_0`: Quantized KV cache to reduce VRAM usage.
- `-fa on`: Enable Flash Attention for faster inference.
- `--parallel 1`: Single concurrent request (avoids memory pressure).
- `--jinja`: Use Jinja2 chat template for proper formatting.

The playbook uses a `notify` handler to trigger `daemon_reload` and restart on config changes.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router | `orin-nano` | `8085` |
| Tier-1 LLM | `z170n` | `8080` |
| Tier-2 LLM | `agx-orin` | `8080` |
| Vision | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002` |
| ST

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:14 AM EST.*
