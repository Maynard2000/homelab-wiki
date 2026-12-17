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
| 1 | `@`-mention match | Direct tier assignment |
| 2 | Length ≥ 601 chars | `STRATEGY` |
| 3 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 4 | ≤ 4 words, no known targets | `CHAT` |
| 5 | Tool keywords (status, deploy, git…) | `CODE` |
| 6 | 3B model fallback call | Model decides |
| 7 | Default fallback | `CODE` |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Hardware Profiles (`profile_infra.yaml`)

Each node's role, services, and loaded models are tracked in the infrastructure profile:

| Node | Role | Key Services |
|------|------|--------------|
| `agx-orin` | tier-2-deep-strategist | llama-server (`:8080`), raphael-rag (`:8002`), qdrant (`:6333`) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server (`:8080`) |
| `orin-nano` | tier-0 router/triage | Router (`:8085`), STT (`:8001`), TTS (`:8880`) |

The profile tracks **defined** (operator intent), **detected** (machine-observed), and **future** (planned) states, with drift calculation between defined and detected.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Z170N node runs `llama-server` via a systemd unit managed by the Ansible playbook `tune-z170n-coder.yml`:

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

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size` — context window (24,576 tokens per homelab-iac README)
- `--cache-type-k q8_0` / `--cache-type-v q8_0` — quantized KV cache to save VRAM
- `-fa on` — Flash Attention enabled
- `--parallel 1` — single concurrent request (avoids VRAM contention)
- `--jinja` — use Jinja2 chat template for proper formatting

### Ansible Playbooks

Deployment is automated via playbooks in `lab-runner/playbooks/`:

- **`tune-z170n-coder.yml`** — configures the Tier-1 llama-server systemd unit, sets model path, context size, and KV cache quantization. Includes a handler that triggers `daemon_reload` and restart on config changes.
- **`z170n.yml`** — additional Z170N provisioning including port and GPU layer configuration.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router | `orin-nano` | `8085` |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:23 AM EST.*
