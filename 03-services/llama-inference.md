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

- **`@`-mentions** take absolute priority. `@router` or `@3b` → `CHAT`; `@14b` or `@tactician` → `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` → `STRATEGY`.
- **Strategy triggers** (keyword match): `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers** (keyword match): `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, and others → `CODE`.
- **Short-prompt fallback**: ≤4 words with no known target keywords → `CHAT`.
- **Final fallback**: if the 3B model call fails or times out, the router re-checks strategy triggers; if none match, it defaults to `CODE`.

## 2. Configuration & Components

### Model Paths & Environment Variables

All endpoints and model identifiers are managed through `config.py`, which reads from a `.env` file:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 strategist |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |

Additional service URLs are also configured: `VISION_URL` (port `8082` on `agx-orin`), `STT_URL` (port `8001` on `orin-nano`), `TTS_URL` (port `8880` on `orin-nano`), `RAG_URL` (port `8002` on `agx-orin`), and `MAPPER_URL` (port `8003` on `orin-nano`).

### Hardware Profiles

From `profile_infra.yaml`, each node's defined services and loaded models are tracked:

| Host | Accelerator | Loaded Model |
|------|-------------|--------------|
| `orin-nano` | Jetson (aarch64) | Qwen2.5-3B-Instruct |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | qwen2.5-coder-7b |
| `agx-orin` | Orin (nvgpu) | Qwen4-35B-A3B-UD-IQ4_XS |

The `agx-orin` node also runs `qdrant` (port `6333`) and `raphael-rag` (port `8002`) as supporting services. A future vision model on port `8082` is planned as on-demand.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of objects with `id` and `url` keys), enabling horizontal scaling without code changes.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The `tune-z170n-coder.yml` Ansible playbook deploys `llama-server` as a systemd service on the Z170N. The unit file template:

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

- **`--n-gpu-layers 99`**: Offloads all layers to GPU (effectively unlimited for models that fit in VRAM).
- **`--ctx-size`**: Context window size (24,576 tokens per the homelab-iac README).
- **`--cache-type-k q8_0` / `--cache-type-v q8_0`**: Quantized KV cache at 8-bit to reduce VRAM pressure.
- **`-fa on`**: Enables

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:35 AM EST.*
