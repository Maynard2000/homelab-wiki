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
| 1 | `@`-mention match | Direct tier |
| 2 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 3 | ≤4 words, no known targets | `CHAT` |
| 4 | Tool keywords (status, deploy, git…) | `CODE` |
| 5 | 3B model fallback call | Model decides |
| 6 | Default fallback | `CODE` |

### Additional Services on Tier Hosts

Beyond inference, `agx-orin` also hosts:

- **Raphael RAG** (`:8002`) — retrieval-augmented generation backend
- **Qdrant** (`:6333`) — vector database
- **Vision model** (`:8082`) — on-demand `Qwen2.5-VL-7B` via systemd socket activation

`orin-nano` additionally runs:

- **STT** (`:8001`) — speech-to-text
- **TTS** (`:8880`) — text-to-speech
- **Mapper** (`:8003`) — infrastructure mapper service

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG backend |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Extra LLM Nodes

The `get_extra_llm_nodes()` function reads `EXTRA_LLM_NODES` (a JSON array of `{id, url}` objects) to support additional inference backends beyond the core three tiers.

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks defined vs. detected state for each node. Current drift status:

| Node | Defined | Detected | Drift |
|------|---------|----------|-------|
| `agx-orin` | active | unreachable | present |
| `maynard-Z170N-Gaming-5` | active | active | none |
| `orin-nano` | active | active | none |

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Z170N runs `llama-server` via a systemd unit managed by the `tune-z170n-coder.yml` Ansible playbook:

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

Key flags:

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size` — context window (24,576 tokens per homelab-iac README)
- `--cache-type-k/v q8_0` — quantized KV cache to save VRAM
- `-fa on` — Flash Attention enabled
- `--parallel 1` — single concurrent request
- `--jinja` — Jinja2 chat template support

### Ansible Playbooks

- **`tune-z170n-coder.yml`** — deploys/updates the Tier-1 systemd unit, triggers `daemon_reload` and restart via handler
- **`z170n.yml`** — base provisioning including `llama-server` port configuration

### Port Summary

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT |
| `orin-nano` | `8880` | TTS |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 inference |
| `agx-orin` | `8080` | Tier

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:19 AM EST.*
