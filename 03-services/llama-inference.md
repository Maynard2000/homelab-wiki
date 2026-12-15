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

- **`@`-mention overrides** — explicit routing: `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Short-prompt CHAT gate** — prompts ≤4 words with no known target host or file extension default to CHAT.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `deploy`, `git`, `restart`, `wiki`, `log` route to CODE.
- **Fallback** — if the 3B model call times out or fails, the router re-checks strategy triggers; otherwise defaults to CODE.

## 2. Configuration & Components

### Model Paths & Aliases

| Host | Model Identifier | Alias / Path |
|------|------------------|--------------|
| `orin-nano` | Qwen2.5-3B-Instruct | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `maynard-Z170N-Gaming-5` | Qwen2.5-Coder-7B | `qwen2.5-coder-7b` |
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS | `/opt/models/UD-IQ4_XS/…-00001-of-00002.gguf` |

All model paths are configurable via environment variables in `config.py` (`ORIN_NANO_MODEL`, `Z170N_MODEL`, `ORIN_MODEL`).

### Key `llama-server` Flags (Tier-1 reference)

The Ansible playbook (`tune-z170n-coder.yml`) reveals the canonical flag set used across tiers:

| Flag | Value | Purpose |
|------|-------|---------|
| `--n-gpu-layers` | `99` | Offload all layers to GPU |
| `--ctx-size` | `24576` | Context window (24K tokens) |
| `--parallel` | `1` | Single concurrent request |
| `--jinja` | — | Enable Jinja chat template |
| `--cache-type-k` | `q8_0` | 8-bit quantized KV cache (key) |
| `--cache-type-v` | `q8_0` | 8-bit quantized KV cache (value) |
| `-fa on` | — | Flash Attention enabled |

The `q8_0` KV cache quantization is critical on VRAM-constrained hardware (e.g., the 1080 Ti's 11 GB), allowing the full 24K context window to fit in memory.

### Service URLs (from `config.py`)

| Service | URL Pattern |
|---------|-------------|
| Router (Tier-0) | `http://orin-nano.home:8085/v1` |
| Tier-1 LLM | `http://z170n.home` (port `8080`) |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` |
| Vision (on-demand) | `http://agx-orin.home:8082/v1/chat/completions` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` |
| RAG | `http://agx-orin.home:8002` |

## 3. Deployment & Wiring

### Systemd Service Unit

Each `llama-server` instance runs as a systemd service (`llama-server.service`). The unit template from the Ansible playbook:

```ini
[Unit]
After=network.target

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
  --alias {{ alias }}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key behaviors: `Restart=always` with a 5-second delay ensures resilience. The `WantedBy=multi-user.target` binding starts the service at boot.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Deploy/update Tier-1 llama-server |
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Full Z170N provisioning |

Playbooks use Jinja2 templating for host-specific variables (`model_path`, `bind_port`, `ctx

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:14 AM EST.*
