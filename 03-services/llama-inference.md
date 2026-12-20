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

### Classification Heuristics

| Trigger Type | Examples | Result |
|---|---|---|
| `@`-mentions | `@router`, `@3b` | `CHAT` |
| `@`-mentions | `@14b`, `@tactician` | `CODE` |
| `@`-mentions / length | `@32b`, `@35b`, `@think`, ≥601 chars | `STRATEGY` |
| Strategy keywords | architect, refactor, playbook, systemd | `STRATEGY` |
| Tool keywords | status, deploy, git, restart, gpu | `CODE` |
| Short & no targets | ≤4 words, no known hostnames | `CHAT` |
| Fallback | 3B model single-word classification | varies |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configurable via environment variables with sensible defaults:

| Variable | Default | Purpose |
|---|---|---|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 deep strategist |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 fast tactician |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Hardware Profiles (`profile_infra.yaml`)

Each node is tracked with defined vs. detected state for drift monitoring:

| Node | Hardware | Role | Drift |
|---|---|---|---|
| `orin-nano` | Jetson Nano (aarch64) | Tier-0 router | tracked |
| `maynard-Z170N-Gaming-5` | i7-6700K + GTX 1080 Ti | Tier-1 tactician | none |
| `agx-orin` | Jetson AGX Orin (32 GB) | Tier-2 strategist | present |

The `agx-orin` shows drift: its defined state expects active status but detected state reports unreachable. Its loaded model on `:8080` is `Qwen4-35B-A3B-UD-IQ4_XS`.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Z170N's `llama-server` is managed via a systemd unit deployed through Ansible (`tune-z170n-coder.yml`):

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

Key flags:

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size` — context window (24,576 tokens per README)
- `--cache-type-k q8_0` / `--cache-type-v q8_0` — quantized KV cache to save VRAM
- `-fa on` — Flash Attention enabled
- `--parallel 1` — single concurrent request
- `--jinja` — Jinja2 chat template support

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `tune-z170n-coder.yml` | Z170N | Deploy/configure Tier-1 llama-server |
| `z170n.yml` | Z170N | General Z170N provisioning |

The playbook uses a handler (`Restart llama-server`) that triggers `daemon_reload` and `state: restarted` whenever the unit file changes.

### Port Map

| Service | Host | Port |
|---|---|---|
| Triage router | `orin-nano` | `8085` |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 LLM

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:58 PM EST.*
