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
- **Tool triggers** — keywords like `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`, `service` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **Final fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; otherwise defaults to CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service URLs include `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), and `RAG_URL` (`:8002` on `agx-orin`).

### Infrastructure Profile (`profile_infra.yaml`)

The profile tracks each node's defined roles, services, and drift status:

- **`agx-orin`** — defined role: `tier-2-deep-strategist`. Runs `llama-server` on `:8080`, `qdrant` on `:6333`, and `raphael-rag` on `:8002`. Current drift: **present** (status defined as `active` but detected as `unreachable`).
- **`maynard-Z170N-Gaming-5`** — defined role: `tier-1-fast-tactician`. Runs `llama-server` on `:8080` with `qwen2.5-coder-7b`. Drift: **none**.
- **`orin-nano`** — hosts the triage router and edge services.

### Hardware Specs

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB) |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu (32 GB unified) |
| `orin-nano` | NVIDIA Jetson Orin Nano (aarch64) | Integrated |

## 3. Deployment & Wiring

### systemd Service Unit (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit for `llama-server` on the Z170N:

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

[Install]
WantedBy=multi-user.target
```

Key flags:

- **`--n-gpu-layers 99`** — offload all layers to GPU.
- **`--ctx-size`** — context window (24,576 tokens per homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`** — quantized KV cache to reduce VRAM usage.
- **`-fa on`** — enable Flash Attention.
- **`--parallel 1`** — single concurrent request (avoids VRAM contention).
- **`--jinja`** — use Jinja2 chat template for proper formatting.

### Port Map

| Service | Host | Port |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:03 PM EST.*
