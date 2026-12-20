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

- **`@`-mention overrides** — explicit routing: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-prompt CHAT** — ≤4 words with no known target host/file extension → CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `deploy`, `git`, `restart`, `rag`, `wiki` → CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; default is CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py` with `.env` overrides:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service endpoints include `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), and `RAG_URL` (`:8002` on `agx-orin`).

### Hardware Profiles

Per `profile_infra.yaml`, each node's role and loaded model are tracked:

- **`orin-nano`** — Tier-0 triage, runs Qwen2.5-3B-Instruct on port `8085`.
- **`maynard-Z170N-Gaming-5`** — Tier-1, Intel i7-6700K + GTX 1080 Ti (11 GB VRAM), runs `qwen2.5-coder-7b` on port `8080`.
- **`agx-orin`** — Tier-2, NVIDIA Jetson AGX Orin (32 GB unified RAM), runs Qwen4-35B-A3B-UD-IQ4_XS on port `8080`. Also hosts Qdrant (`:6333`) and Raphael-RAG (`:8002`).

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic addition of inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service (Z170N Example)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` systemd unit:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent requests to one (appropriate for single-GPU setups).

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B) | `orin-nano` | `8085` |
| Tier-1 LLM (7B) | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 LLM (35B) | `agx-orin` | `8080` |
| Vision (VL-7B) | `agx-orin` | `8082` |
| Raphael-RAG | `agx-orin` | `8002` |
| Qdrant | `agx-orin` | `6333` |
| STT | `or

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:59 PM EST.*
