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

- **`@`-mentions** provide hard overrides: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** include: architect, refactor, surgery, multi-file, diagnose, root cause, strategy, design, ansible, playbook, systemd.
- **Tool triggers** (→ CODE) include: hardware, ram, status, health, scan, check, temp, uptime, inventory, search, rag, wiki, log, restart, deploy, git, service, node, gpu, and more.
- **Short prompts** (≤4 words) with no known target keywords default to CHAT.
- **Fallback**: if the 3B model call times out or fails, the router re-checks strategy triggers and defaults to CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and endpoints are centralized in `config.py` and overridable via `.env`:

| Variable | Default Value |
|----------|---------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` |
| `Z170N_LLM_URL` | `http://z170n.home` |

Additional service endpoints on `orin-nano` include STT (`:8001`), TTS (`:8880`), and a mapper service (`:8003`). On `agx-orin`, the RAG service runs on `:8002` and a vision endpoint (on-demand `Qwen2.5-VL-7B`) on `:8082`.

### Hardware Profiles

| Node | CPU / SoC | Accelerator | RAM |
|------|-----------|-------------|-----|
| `orin-nano` | ARM SoC (Jetson Nano class) | Integrated GPU | Shared |
| `maynard-Z170N-Gaming-5` | Intel i7-6700K @ 4.00 GHz | GTX 1080 Ti (11 GB) | System RAM |
| `agx-orin` | NVIDIA Jetson AGX Orin (aarch64) | Orin nvgpu | 32 GB unified |

The `profile_infra.yaml` file tracks defined vs. detected state for each node, including loaded models and service drift. For example, `maynard-Z170N-Gaming-5` is confirmed running `qwen2.5-coder-7b` on `:8080` with no drift, while `agx-orin` currently shows `drift: present` (defined as active but detected unreachable).

### llama-server Flags (Tier-1 Example)

The Ansible playbook for the Z170N node configures `llama-server` with these key flags:

- `--n-gpu-layers 99` — offload all layers to GPU
- `--ctx-size {{ ctx_size }}` — configurable context window (24,576 tokens per README)
- `--parallel 1` — single concurrent request
- `--jinja` + `--chat-template-file` — Jinja2 chat template for proper formatting
- `--cache-type-k q8_0 --cache-type-v q8_0` — quantized KV cache to save VRAM
- `-fa on` — Flash Attention enabled
- `--alias qwen2.5-coder-14b` — model alias for API identification

## 3. Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B) | `orin-nano` | `8085` |
| Tier-1 Coder | `maynard-Z170N-Gaming-5` | `8080` |
| Tier-2 Strategist | `agx-orin` | `8080` |
| Vision (on-demand) | `agx-orin` | `8082` |
| RAG | `agx-orin` | `8002` |
| STT | `orin-nano` | `8001` |
| TTS | `orin-nano` | `8880` |

### Systemd Service

Each `llama-server` instance runs as a systemd unit (`llama-server.service`) with:

- `Type=simple`, `Restart=always`, `RestartSec=5`
- `User={{ service_user }}` — dedicated service account
- `After=network.target` — starts after network is up
- `WantedBy=multi-user.target` — enabled at boot

### Ansible Playbooks

Deployment is managed via `homelab-iac` playbooks:

- **`z17

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:23 AM EST.*
