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

- **`@`-mention overrides** — explicit user intent always wins. `@router` or `@3b` forces `CHAT`; `@14b` or `@tactician` forces `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` forces `STRATEGY`.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` route to Tier-2.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `service` route to Tier-1.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to `CHAT`.
- **Final fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers and defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py`, which reads from a `.env` file:

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs include `VISION_URL` (`:8082` on `agx-orin` for on-demand `Qwen2.5-VL-7B`), `STT_URL` (`:8001` on `orin-nano` for speech-to-text), `TTS_URL` (`:8880` on `orin-nano` for text-to-speech), and `RAG_URL` (`:8002` on `agx-orin` for retrieval-augmented generation).

### Hardware Profiles

**Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K @ 4.00 GHz, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-7B` on port `8080` with `--n-gpu-layers 99` (full GPU offload). The Ansible playbook (`tune-z170n-coder.yml`) also supports a `Qwen2.5-Coder-14B` variant with `24,576` context, `q8_0` KV cache quantization, Flash Attention (`-fa on`), and `--parallel 1`.

**Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin Developer Kit (aarch64, 32 GB unified RAM). Runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` with `24,576` context, `q8_0` KV cache, Flash Attention, and `--parallel 1`. Also hosts Qdrant (`:6333`) and Raphael-RAG (`:8002`).

**Tier-0 (`orin-nano`):** Jetson-class edge device. Hosts the triage router (`:8085`), STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`).

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of objects with `id` and `url` keys), allowing dynamic addition of inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service Template

Each `llama-server` instance runs as a systemd service managed by Ansible. The canonical unit from `tune-z170n-coder.yml`:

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

Key flags: `--n-gpu-layers 99` forces all layers onto GPU; `--

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:58 AM EST.*
