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

### Supporting Services on `agx-orin`

Beyond the primary LLM on port `8080`, `agx-orin` hosts:

- **Raphael RAG** (`:8002`) — retrieval-augmented generation service (`raphael-rag.service`).
- **Qdrant** (`:6333`) — vector database backing the RAG pipeline (`qdrant.service`).
- **Vision model** (`:8082`) — on-demand `Qwen2.5-VL-7B` via systemd socket activation.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoint URLs and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |

An `EXTRA_LLM_NODES` variable accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### Tier-1 systemd Unit (Z170N)

The `llama-server` service on the GTX 1080 Ti host is managed via Ansible playbook `tune-z170n-coder.yml`. Key flags:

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

Notable settings: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to fit within 11 GB VRAM, and `-fa on` enables Flash Attention. The service uses `Restart=always` with a 5-second restart delay.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for drift monitoring. Current status:

| Node | Role | Drift | Loaded Model |
|------|------|-------|--------------|
| `orin-nano` | Tier-0 triage | — | Qwen2.5-3B-Instruct |
| `maynard-Z170N-Gaming-5` | Tier-1 tactician | None | qwen2.5-coder-7b |
| `agx-orin` | Tier-2 strategist | Present | Qwen4-35B-A3B-UD-IQ4_XS |

`agx-orin` shows drift because its `registered` flag is `false` and its detected status is `unreachable`, despite having a loaded model on `:8080`.

## 3. Deployment & Wiring

### Port Map

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Triage router | `orin-nano` | `8085` | HTTP |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` | HTTP |
| Tier-2 LLM | `agx-orin` | `8080` | HTTP |
| Vision model | `agx-orin` | `8082` | HTTP |
| Raphael RAG | `agx-orin` | `8002` | HTTP |
| Qdrant | `agx-orin` | `6333`

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:36 AM EST.*
