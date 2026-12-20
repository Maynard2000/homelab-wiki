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
| `@`-mentions | `@32b`, `@35b`, `@strategist`, `@think` | `STRATEGY` |
| Length ≥ 601 chars | Any long prompt | `STRATEGY` |
| Strategy keywords | architect, refactor, playbook, systemd | `STRATEGY` |
| Tool keywords | status, deploy, git, restart, gpu | `CODE` |
| Short + no targets | ≤ 4 words, no file/host refs | `CHAT` |
| Fallback | 3B model single-word classification | Varies |

If the 3B model call times out or fails, the router falls back to a final keyword check and defaults to `CODE` unless strategy triggers are found.

---

## 2. Configuration & Components

### Hardware & Model Mapping

| Host | Hardware | Model | Port |
|---|---|---|---|
| `orin-nano` | Jetson Nano (ARM) | Qwen2.5-3B-Instruct-Q4_K_M | `8085` |
| `maynard-Z170N-Gaming-5` | i7-6700K + GTX 1080 Ti | Qwen2.5-Coder-7B | `8080` |
| `agx-orin` | Jetson AGX Orin (32 GB) | Qwen4-35B-A3B-UD-IQ4_XS | `8080` |

The `config.py` module centralizes all endpoint URLs via environment variables with sensible defaults:

- **`ROUTER_URL`** → `http://orin-nano.home:8085/v1`
- **`Z170N_LLM_URL`** → `http://z170n.home`
- **`ORIN_LLM_URL`** → `http://agx-orin.home:8080/v1`
- **`VISION_URL`** → `http://agx-orin.home:8082/v1/chat/completions` (on-demand Qwen2.5-VL-7B)

Additional services on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). The `agx-orin` also hosts Qdrant (`:6333`) and the RAG service (`:8002`).

### llama-server Key Flags

All tiers share a common flag pattern managed via Ansible templates:

| Flag | Purpose |
|---|---|
| `--n-gpu-layers 99` | Offload all layers to GPU |
| `--ctx-size 24576` | 24K context window |
| `--parallel 1` | Single concurrent request |
| `--jinja` | Enable Jinja chat templates |
| `--cache-type-k q8_0` | Quantized KV cache (keys) |
| `--cache-type-v q8_0` | Quantized KV cache (values) |
| `-fa on` | Flash Attention enabled |
| `--alias` | Model alias for API responses |

The `q8_0` KV cache quantization reduces VRAM pressure significantly—critical on the 1080 Ti's 11 GB VRAM and the AGX Orin's unified memory architecture.

---

## 3. Deployment & Wiring

### Systemd Service Unit

Each `llama-server` instance runs as a systemd service (`llama-server.service`) with `Restart=always` and `RestartSec=5`. The unit template (managed by Ansible) specifies:

- **`Type=simple`** — foreground process management.
- **`User={{ service_user }}`** — dedicated non-root service account.
- **`ExecStart`** — full `llama-server` invocation with model path, bind host/port, and all tuning flags.
- **`WantedBy=multi-user.target`** — starts on boot.

### Ansible Playbooks

Deployment is automated via playbooks in `homelab-iac/playbooks/`:

- **`z170n.yml`** — configures the Tier-1 Coder server on `maynard-Z170N-Gaming-5`.
- **`tune-z170n-coder.yml`** — tunes the 1080 Ti Coder server with Qwen2.5-Coder-14B (upgraded variant).

Both playbooks use a handler (`Restart llama-server`) that triggers `daemon_reload` and service restart when configuration changes are applied.

### Port Map

| Service | Host | Port |
|---|---|---|
| Triage Router | `orin-nano` | `8085` |
| LLM (Tier-1) | `maynard-Z170N-Gaming-5` | `8080` |
| LLM (Tier-2) | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| STT | `orin-nano` | `8001` |
| TTS | `orin

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:57 AM EST.*
