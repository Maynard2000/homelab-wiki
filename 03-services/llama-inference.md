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
| 1 | `@router` or `@3b` mention | `CHAT` |
| 2 | `@14b` or `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, ansible…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Final fallback | `CODE` |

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
| Router (Tier-0) | `http://orin-nano.home:8085/v1` |
| Tier-1 (Z170N) | `http://z170n.home` (port `8080`) |
| Tier-2 (AGX Orin) | `http://agx-orin.home:8080/v1` |
| Vision (AGX Orin) | `http://agx-orin.home:8082/v1/chat/completions` |
| STT (orin-nano) | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS (orin-nano) | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG (AGX Orin) | `http://agx-orin.home:8002` |

### Hardware Profiles

- **Tier-0 (`orin-nano`):** NVIDIA Jetson-class SoC, aarch64 architecture. Runs the 3B triage model plus STT/TTS services.
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K @ 4.00 GHz, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `qwen2.5-coder-7b` with `--n-gpu-layers 99` (full offload).
- **Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin Developer Kit, aarch64, 32 GB unified RAM. Runs `Qwen4-35B-A3B-UD-IQ4_XS` (MoE architecture) with Qdrant vector DB on port `6333` and RAG service on port `8002`.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic addition of inference backends without config file changes.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Z170N's `llama-server` is managed via a systemd unit deployed by the `tune-z170n-coder.yml` Ansible playbook:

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

- `--n-gpu-layers 99`: Offloads all layers to GPU VRAM.
- `--ctx-size`: Context window (24,576 tokens per homelab-iac README).
- `--cache-type-k q8_0` / `--cache-type-v q8_0`: Quantized KV cache to save VRAM.
- `-fa on`: Flash Attention enabled.
- `--parallel 1`: Single concurrent request (avoids VRAM contention).
- `--jinja`: Uses Jinja2 chat template for proper formatting.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `tune-z170n-coder.yml` | Z170N | Deploy/configure llama-server systemd unit |
| `z1

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:43 PM EST.*
