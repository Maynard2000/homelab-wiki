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

| Trigger | Result |
|---------|--------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think`, len ≥ 601 | STRATEGY |
| Keywords: architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd | STRATEGY |
| Keywords: hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, service, node, gpu | CODE |
| ≤ 4 words with no known target | CHAT |
| Fallback (3B model call) | Model decides |

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are managed through `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |

Additional service endpoints include `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), and `RAG_URL` (`:8002` on `agx-orin`).

### Hardware Profiles

- **Tier-0 (`orin-nano`):** NVIDIA Jetson Orin Nano, aarch64 architecture. Runs the 3B triage model and serves as the gateway node for STT, TTS, and the mapper service.
- **Tier-1 (`maynard-Z170N-Gaming-5`):** Intel i7-6700K @ 4.00 GHz with NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-7B` with `--n-gpu-layers 99` for full GPU offload.
- **Tier-2 (`agx-orin`):** NVIDIA Jetson AGX Orin Developer Kit with 32 GB unified RAM, aarch64 architecture. Runs the 35B MoE model for deep reasoning tasks.

### Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file tracks each node's defined roles, services, and drift status. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services including `qdrant` (`:6333`), `raphael-rag` (`:8002`), and `llama-server` (`:8080`). The `maynard-Z170N-Gaming-5` is defined as `tier-1-fast-tactician` with `llama-server` on port `8080`.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` deploys the llama-server systemd unit on the Z170N:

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

Key flags: `--n-gpu-layers 99` forces all layers to GPU, `--cache-type-k q8_0` and `--cache-type-v q8_0` use 8-bit quantized KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent requests to one (appropriate for single-GPU setups).

### Port Map

| Service | Host | Port |
|---------|------|------|
| Triage Router | `orin-nano` | `8085` |
| Tier-1 LLM | `maynard-Z170N-Gaming-5` | `8

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:43 PM EST.*
