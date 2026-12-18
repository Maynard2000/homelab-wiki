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

### Classification Triggers

| Category | `@`-Mentions | Keyword Examples |
|----------|-------------|-----------------|
| CHAT | `@router`, `@3b` | Short prompts (≤4 words) with no known targets |
| CODE | `@14b`, `@tactician` | `git`, `deploy`, `restart`, `search`, `status` |
| STRATEGY | `@32b`, `@35b`, `@strategist`, `@think` | `architect`, `refactor`, `ansible`, `playbook` |

If no heuristic matches, the 3B model is queried as a fallback classifier. If that call times out or fails, the default is `CODE` unless strategy keywords are detected.

---

## 2. Configuration & Components

### Tier-0: `orin-nano` (Router)

- **Model:** `Qwen2.5-3B-Instruct-Q4_K_M.gguf` at `/opt/models/`
- **Port:** `8085` (router endpoint), `8080` (direct LLM)
- **Role:** Lightweight triage, STT (`:8001`), TTS (`:8880`), and mapper (`:8003`) services
- **Config:** `ROUTER_URL` points to `http://orin-nano.home:8085/v1`

### Tier-1: `maynard-Z170N-Gaming-5` (Fast Tactician)

- **Hardware:** Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM)
- **Model:** `qwen2.5-coder-7b` (detected running) / `Qwen2.5-Coder-14B-Instruct` (defined in IaC)
- **Port:** `8080`
- **Key flags:** `--n-gpu-layers 99`, `--ctx-size 24576`, `--parallel 1`, `--jinja`, `--cache-type-k q8_0`, `--cache-type-v q8_0`, `-fa on`
- **Alias:** `qwen2.5-coder-14b` (when running the 14B variant)

### Tier-2: `agx-orin` (Deep Strategist)

- **Hardware:** NVIDIA Jetson AGX Orin (32 GB Unified RAM)
- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF, 2 shards)
- **Port:** `8080` (LLM), `8082` (vision, on-demand)
- **Key flags:** `--ctx-size 24576`, `q8_0` KV cache, Flash Attention, `--parallel 1`
- **Additional services:** Qdrant (`:6333`), Raphael-RAG (`:8002`)

### Environment Variables (`config.py`)

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLM_HOST` | `127.0.0.1` | Primary LLM host |
| `LLM_PORT` | `8080` | Primary LLM port |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `EXTRA_LLM_NODES` | `[]` (JSON array) | Additional nodes |

---

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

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

A handler triggers `daemon_reload` and restart on config changes.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8080` | 3B LLM |
| `orin-nano` | `8001` | STT |
| `orin-nano` | `8880` | TTS |
| `z170n` | `8080` | Coder 7B/14B |
| `agx-orin` |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:12 PM EST.*
