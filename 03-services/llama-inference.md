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

**Classification heuristics in detail:**

- **`@`-mention overrides** take absolute priority. `@router` or `@3b` forces `CHAT`; `@14b` or `@tactician` forces `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` forces `STRATEGY`.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (e.g., `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`) route to `CODE`.
- **Short prompts** (≤4 words) with no known target references default to `CHAT`.
- **Fallback**: if the 3B model call times out or fails, the router re-checks strategy triggers and defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |

Additional service URLs are also defined: `VISION_URL` (port `8082` on `agx-orin`), `STT_URL` (port `8001` on `orin-nano`), `TTS_URL` (port `8880` on `orin-nano`), and `RAG_URL` (port `8002` on `agx-orin`).

### Infrastructure Profile (`profile_infra.yaml`)

The profile declares each node's defined roles, services, and drift status:

- **`agx-orin`**: roles `tier-2-deep-strategist` and `edge-ai-worker`. Services: `llama-server` (`:8080`), `qdrant` (`:6333`), `raphael-rag` (`:8002`). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`. Drift: **present** (currently unreachable).
- **`maynard-Z170N-Gaming-5`**: roles `tier-1-fast-tactician` and `bare-metal-inference`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Service: `llama-server` (`:8080`). Loaded model: `qwen2.5-coder-7b`. Drift: **none**.
- **`orin-nano`**: registered, hosts the triage router and edge services.

### Extra LLM Nodes

`config.py` supports an `EXTRA_LLM_NODES` environment variable accepting a JSON array of `{id, url}` objects, allowing dynamic registration of additional inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` systemd unit. Key flags from the `ExecStart` directive:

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

| Flag | Purpose |
|------|---------|
| `--n-gpu-layers 99` | Offload all layers to GPU |
| `--ctx-size` | Context window (24,576 tokens) |
| `--parallel 1` | Single concurrent request |
| `--cache-type-k/v q8_0` | 8-bit quantized KV cache |
| `-fa on` | Flash Attention enabled |
| `--jinja` | Jinja2 chat template support |

The service is configured with `Restart=always` and `RestartSec=5`. The Ansible handler `Restart llama-server` triggers `daemon_reload` and `state: restarted` on template changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `or

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:59 AM EST.*
