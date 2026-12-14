# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab runs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier targets a specific hardware class and reasoning depth, ensuring efficient resource utilization—low-latency responses for simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

### Triage Router (`router_triage.py`)

The triage router classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. Classification uses keyword heuristics, `@`-mention overrides, word-count thresholds, and a fallback call to the 3B model with a strict single-word system prompt.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count (≥601 chars → `STRATEGY`).
3. Ambiguous prompts are sent to the 3B model (`max_tokens: 6`, `temperature: 0.0`) with a 2.5-second timeout.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) directs the caller to forward the full request to the appropriate `llama-server` endpoint.

**Classification heuristics (priority order):**

| Rule | Result |
|------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| ≤4 words with no known targets | `CHAT` |
| Tool keywords (status, deploy, git, etc.) | `CODE` |
| Fallback: 3B model call | Model decides |
| Default on failure | `CODE` |

## 2. Configuration & Components

### Tier-0: Router / Triage (`orin-nano`)

| Setting | Value |
|---------|-------|
| Model path | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| API endpoint | `http://orin-nano.home:8085/v1` |
| Role | Prompt classification + lightweight chat |

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM) |
| Model | `qwen2.5-coder-7b` (detected) / `Qwen2.5-Coder-14B-Instruct` (defined) |
| API endpoint | `http://192.168.1.103:8080/v1` |
| Context size | 24,576 tokens |
| KV cache | `q8_0` (both K and V) |
| GPU layers | 99 (all offloaded) |
| Parallel slots | 1 |
| Flash Attention | Enabled (`-fa on`) |
| Chat template | Jinja (`--jinja`, template file via Ansible var) |
| Alias | `qwen2.5-coder-14b` |

> **Note:** The `profile_infra.yaml` detects `qwen2.5-coder-7b` running on `:8080`, while the homelab-iac README and Ansible playbook reference `Qwen2.5-Coder-14B-Instruct`. This drift indicates a model swap is planned or in progress.

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin (32 GB Unified RAM) |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS` (multi-part GGUF) |
| API endpoint | `http://agx-orin.home:8080/v1` |
| Context size | 24,576 tokens |
| KV cache | `q8_0` |
| Flash Attention | Enabled |
| Parallel slots | 1 |
| Vision (on-demand) | `Qwen2.5-VL-7B` on `:8082` (systemd socket) |

### Supporting Services on `agx-orin`

| Service | Port | Unit |
|---------|------|------|
| Qdrant (vector DB) | `6333` | `qdrant.service` |
| Raphael RAG | `8002` | `raphael-rag.service` |
| llama-server (LLM) | `8080` | `llama-server.service` |

## 3. Deployment & Wiring

### systemd Service Template (Tier-1 example)

The Ansible playbook `tune-z170n-coder.yml` deploys a systemd unit:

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

Key flags explained:

- `--n-gpu-layers 99`: Offload all layers to GPU.
- `--cache-type-k/v q8_0`: 8-bit quantized KV cache to reduce VRAM pressure.
- `-fa on`: Flash Attention for faster inference.
- `--parallel 1`: Single concurrent request (avoids context splitting).
- `--jinja`: Use Jinja2 chat template for proper token formatting.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router (3B) |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N` | `8080` | Tier-1 LLM |
| `agx-orin` | `8080` | Tier-2 LLM |
|

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:38 PM EST.*
