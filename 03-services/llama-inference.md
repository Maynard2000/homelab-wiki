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

| Trigger | Result |
|---------|--------|
| `@router`, `@3b` | `CHAT` |
| `@14b`, `@tactician` | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, ≥601 chars | `STRATEGY` |
| Keywords: architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd | `STRATEGY` |
| Keywords: hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, service, node, gpu | `CODE` |
| ≤4 words with no known target names | `CHAT` |
| Fallback (3B model call) | Model decides |

If the 3B model call times out or fails, the router falls back to keyword matching and defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Aliases

Each tier's model is configured via environment variables in `config.py`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model on `agx-orin` is a multi-part GGUF (split across two shards), quantized to `IQ4_XS` format. The Tier-1 model on the Z170N runs as `qwen2.5-coder-7b` (detected state) with the alias `qwen2.5-coder-14b` configured in the Ansible playbook for the 1080 Ti variant.

### Service Endpoints

All service URLs are derived from `config.py` environment variables:

| Service | URL Pattern |
|---------|-------------|
| Router (Tier-0) | `http://orin-nano.home:8085/v1` |
| Tier-1 LLM | `http://z170n.home` (port `8080`) |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` |
| Vision (on-demand) | `http://agx-orin.home:8082/v1/chat/completions` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG | `http://agx-orin.home:8002` |

Additional LLM nodes can be registered via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), parsed by `get_extra_llm_nodes()`.

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator |
|------|-----------|-------------------|
| `orin-nano` | ARM SoC (Jetson) | Integrated nvgpu |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | NVIDIA GTX 1080 Ti (11 GB VRAM) |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu (32 GB unified) |

## 3. Deployment & Wiring

### systemd Service (Z170N Tier-1)

The `llama-server` on the Z170N is managed via a systemd unit deployed by the Ansible playbook `tune-z170n-coder.yml`. Key flags:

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

Notable flags: `--n-gpu-layers 99` offloads all layers to the 1080 Ti, `--cache-type-k q8_0` and `--cache-type-v q8_0` use 8-bit quantized KV cache to fit within 11 GB VRAM, `-fa on` enables Flash Attention, and `--parallel 1` restricts to a single concurrent request. The service restarts automatically after 5 seconds on failure.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Deploy/configure Tier-1 llama-server |
| `z170n.yml

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:29 AM EST.*
