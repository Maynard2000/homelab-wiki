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

| Rule | Result |
|------|--------|
| `@router`, `@3b` in prompt | `CHAT` |
| `@14b`, `@tactician` in prompt | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, or len ≥ 601 | `STRATEGY` |
| Strategy keywords (architect, refactor, ansible, etc.) | `STRATEGY` |
| ≤ 4 words and no known targets | `CHAT` |
| Tool keywords (status, deploy, git, etc.) | `CODE` |
| Fallback: 3B model classification call | Model decides |
| Default on timeout/failure | `CODE` |

### Supporting Services on `agx-orin`

Beyond the Tier-2 LLM, `agx-orin` hosts:

- **Qdrant** (port `6333`) — vector database for RAG retrieval.
- **Raphael-RAG** (port `8002`) — retrieval-augmented generation service.
- **Vision model** (port `8082`) — on-demand `Qwen2.5-VL-7B` via systemd socket activation.

---

## 2. Configuration & Components

### Environment Variables (`config.py`)

All host/port/model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 GGUF path |

An `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` dicts for additional backends beyond the core three.

### Tier-1 systemd Unit (Z170N)

The `llama-server` service on `maynard-Z170N-Gaming-5` is managed via Ansible playbook `tune-z170n-coder.yml`. Key flags:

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

Notable settings: `--n-gpu-layers 99` offloads all layers to the GTX 1080 Ti; `--cache-type-k/v q8_0` uses 8-bit quantized KV cache to fit within 11 GB VRAM; `-fa on` enables Flash Attention; `--parallel 1` restricts to a single concurrent request.

### Tier-2 Configuration (AGX Orin)

Per `profile_infra.yaml`, `agx-orin` runs `llama-server` on port `8080` with the `Qwen4-35B-A3B-UD-IQ4_XS` model (a 2-file GGUF split). The `homelab-iac/README.md` documents this tier using `24,576` context, `q8_0` KV cache, Flash Attention, and `--parallel 1`.

---

## 3. Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper service |
| `maynard-Z170N-Gaming-5` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `6333` | Qdrant vector DB |
| `agx-orin` | `8002` | Raphael-R

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:20 AM EST.*
