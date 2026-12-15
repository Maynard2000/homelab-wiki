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

- **`@`-mention overrides** — explicit user intent always wins. `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `service`, `gpu` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **LLM fallback** — if all heuristics are inconclusive, the 3B model is called with a strict system prompt requiring a single-word answer. If the LLM call fails or times out, the default is CODE (unless strategy triggers are present, in which case STRATEGY).

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are managed through `config.py` with `.env` overrides:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coder model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |

Additional service URLs are also configured: `VISION_URL` (port `8082` on `agx-orin` for on-demand `Qwen2.5-VL-7B`), `STT_URL` (port `8001` for speech-to-text), `TTS_URL` (port `8880` for text-to-speech), and `RAG_URL` (port `8002` for retrieval-augmented generation).

### llama-server Flags (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` reveals the canonical `llama-server` invocation:

```
llama-server \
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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--ctx-size` sets context window (24,576 tokens per the README), `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent requests to one (critical on VRAM-constrained hardware).

### Hardware Specs

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `orin-nano` | ARM SoC | Integrated (nvgpu) |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB) |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu (32 GB unified) |

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Triage Router | `orin-nano` | `8085` |
| Tier-1 Coder LLM | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 Strategist LLM | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG Service | `agx-orin` | `8002` |
| STT (Speech-to-Text) | `orin-nano` | `8001` |
| TTS (Text-to-Speech) | `orin-nano` | `8880` |

### Systemd & Ansible

Each `llama-server` instance runs as a systemd service (`llama-server.service`) with `

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:19 AM EST.*
