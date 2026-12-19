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
- **Tool triggers** — keywords like `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`, `wiki`, `rag` route to CODE.
- **Short-prompt heuristic** — ≤4 words with no known target names → CHAT.
- **Fallback** — if the 3B model call times out or fails, the router defaults to STRATEGY if strategy triggers are present, otherwise CODE.

### Supporting Services

Beyond the three inference tiers, `config.py` exposes additional service endpoints:

| Service | Host | Port | Purpose |
|---------|------|------|---------|
| Vision | `agx-orin` | `8082` | Qwen2.5-VL-7B (on-demand) |
| STT | `orin-nano` | `8001` | Speech-to-text |
| TTS | `orin-nano` | `8880` | Text-to-speech |
| RAG | `agx-orin` | `8002` | Raphael RAG retrieval |
| Mapper | `orin-nano` | `8003` | Infra mapper |

An `EXTRA_LLM_NODES` environment variable allows dynamic registration of additional inference endpoints as JSON objects with `id` and `url` fields.

## 2. Configuration & Components

### Model Paths & Aliases

Each tier's model is configured via environment variables with sensible defaults in `config.py`:

| Tier | Env Var | Default Model Path |
|------|---------|--------------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model is a multi-part GGUF (split into at least two shards), reflecting its larger parameter count.

### Hardware Profiles

From `profile_infra.yaml`, each node's hardware is formally defined:

- **`maynard-Z170N-Gaming-5`** — Intel i7-6700K @ 4.00 GHz, NVIDIA GTX 1080 Ti (11 GB VRAM), x86_64. Role: `tier-1-fast-tactician`.
- **`agx-orin`** — NVIDIA Jetson AGX Orin (32 GB unified RAM), aarch64. Role: `tier-2-deep-strategist`.
- **`orin-nano`** — NVIDIA Jetson Orin Nano. Role: Tier-0 router and edge services.

The profile tracks `defined`, `detected`, and `future` states for each node, enabling drift detection between intended and observed configuration.

### llama-server Flags (Tier-1 Example)

The Ansible playbook for the Z170N node (`tune-z170n-coder.yml`) reveals the canonical `llama-server` invocation:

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

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` restricts to a single concurrent request (appropriate for a single-GPU setup).

## 3. Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT |
| `orin-nano` | `8880` | TTS |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision (on-demand) |
| `agx-orin` | `8002`

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:38 AM EST.*
