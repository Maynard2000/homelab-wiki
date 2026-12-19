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

- **`@`-mention overrides** — explicit user intent always wins. `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy triggers** — keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd` force STRATEGY.
- **Tool triggers** — keywords like `hardware`, `status`, `health`, `restart`, `deploy`, `git`, `gpu`, `log` route to CODE.
- **Short-prompt fallback** — prompts ≤4 words with no known target names default to CHAT.
- **LLM fallback** — if heuristics are inconclusive, the 3B model is called with a strict system prompt demanding a single-word answer.
- **Final default** — if the LLM call times out or fails, the router falls back to STRATEGY if strategy triggers exist, otherwise CODE.

### Supporting Services on `agx-orin`

Beyond the Tier-2 LLM, `agx-orin` hosts:

| Service | Port | Unit |
|---------|------|------|
| Qdrant (vector DB) | `6333` | `qdrant.service` |
| Raphael RAG | `8002` | `raphael-rag.service` |
| llama-server (Tier-2) | `8080` | `llama-server.service` |
| Vision (on-demand) | `8082` | socket-activated |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoint URLs and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 backend |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 backend |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model identifiers are also configurable:

- `ORIN_NANO_MODEL` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- `Z170N_MODEL` → `qwen2.5-coder-7b`
- `ORIN_MODEL` → `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for additional backends beyond the core three.

### Tier-1 systemd Unit (Z170N)

The `llama-server` on the GTX 1080 Ti is managed via a systemd service deployed through Ansible (`tune-z170n-coder.yml`). Key flags:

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

Notable settings: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to fit within the 11 GB VRAM, `-fa on` enables Flash Attention, and `--parallel 1` restricts to a single concurrent request (appropriate for a single consumer GPU).

### Tier-2 Configuration (AGX Orin)

The AGX Orin runs `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts model with 3B active parameters) on 32 GB unified RAM. It uses `q8_0` KV cache, Flash Attention, and `--parallel 1` at 24,576 context length. The model is split across two GGUF shards (`00001-of-00002`).

## 3. Deployment & Wiring

### Ports Summary

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:04 AM EST.*
