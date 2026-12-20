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
| `@`-mention | `@router`, `@3b` | `CHAT` |
| `@`-mention | `@14b`, `@tactician` | `CODE` |
| `@`-mention / length | `@32b`, `@35b`, `@think`, ≥601 chars | `STRATEGY` |
| Strategy keywords | architect, refactor, playbook, systemd | `STRATEGY` |
| Tool keywords | status, deploy, git, restart, gpu | `CODE` |
| Short & no targets | ≤4 words, no known hostnames | `CHAT` |
| Fallback | 3B model single-word classification | varies |

If the 3B fallback times out or fails, the router defaults to `STRATEGY` if strategy keywords are present, otherwise `CODE`.

---

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|---|---|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional services on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). On `agx-orin`, RAG runs on `:8002` and Qdrant vector DB on `:6333`.

### Hardware Profiles

| Host | CPU / SoC | GPU / Accelerator |
|---|---|---|
| `orin-nano` | Jetson (aarch64) | Integrated |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00GHz | GTX 1080 Ti (11 GB) |
| `agx-orin` | Jetson AGX Orin (aarch64) | Orin nvgpu (32 GB unified) |

The `profile_infra.yaml` file tracks defined vs. detected state for each node, including loaded models and drift status. `agx-orin` currently shows drift (defined `active`, detected `unreachable`).

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic registration of additional inference endpoints without code changes.

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` manages the llama-server systemd unit on the 1080 Ti node. Key flags:

```ini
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

Notable settings:

- **`--n-gpu-layers 99`**: Offloads all layers to GPU (VRAM permitting).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: Quantized KV cache to reduce VRAM pressure.
- **`-fa on`**: Enables Flash Attention for faster inference.
- **`--parallel 1`**: Single-slot processing to maximize per-request throughput.
- **`--jinja` + `--chat-template-file`**: Uses Jinja2 chat templates for correct token formatting.

### Port Map

| Host | Port | Service |
|---|---|---|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper |
| `maynard-Z170N-Gaming-5` | `8080` | llama-server (Tier-1) |
| `agx-orin` | `8080` | llama-server (Tier-2) |
| `agx-orin` | `8082` | Vision

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:25 AM EST.*
