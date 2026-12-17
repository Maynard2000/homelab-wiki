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

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py` with `.env` overrides:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Service Endpoints

| Service | URL |
|---------|-----|
| Router (triage) | `http://orin-nano.home:8085/v1` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` |
| Tier-1 LLM | `http://z170n.home` (port `8080`) |
| Vision | `http://agx-orin.home:8082/v1/chat/completions` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG | `http://agx-orin.home:8002` |

### Hardware Profiles

- **Tier-0 (`orin-nano`):** NVIDIA Jetson-class SoC, aarch64 architecture. Runs the 3B triage model and ancillary services (STT, TTS, mapper).
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K @ 4.00 GHz, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-7B` with `--n-gpu-layers 99` (full offload).
- **Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin Developer Kit, aarch64, 32 GB unified RAM. Runs `Qwen4-35B-A3B-UD-IQ4_XS` with Flash Attention and `--parallel 1`.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic registration of additional inference backends without code changes.

## 3. Deployment & Wiring

### systemd Service Template (Tier-1 Example)

The Z170N `llama-server` is managed via an Ansible-deployed systemd unit (`lab-runner/playbooks/tune-z170n-coder.yml`):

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

- `--n-gpu-layers 99`: Offload all layers to GPU (1080 Ti has enough VRAM for the 7B model).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: Quantized KV cache to reduce VRAM pressure.
- `-fa on`: Enable Flash Attention for faster inference.
- `--jinja`: Use Jinja2 chat template for proper message formatting.
- `--parallel 1`: Single concurrent request (VRAM-constrained hardware).

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Deploy/tune Tier-1 llama-server |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | General Z170N provisioning |

Both playbooks use a `Restart llama-server` handler that performs `daemon_reload: true` followed by `state: restarted`, ensuring clean model reloads after config changes.

### Port Map

| Host | Port | Service |
|------|------|---------

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:59 PM EST.*
