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

- **`@`-mentions** — hard override; `@router`/`@3b` → CHAT, `@14b`/`@tactician` → CODE, `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy keywords** — `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Short-prompt CHAT** — ≤4 words with no known target host or file extension → CHAT.
- **Tool/CODE keywords** — `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `service`, `node`, `gpu`, `list`, etc.
- **LLM fallback** — 3B model with a strict single-word system prompt; if it fails or times out, defaults to STRATEGY if strategy keywords are present, otherwise CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host addresses are managed through `config.py` with `.env` overrides:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM endpoint |

Additional service URLs are also configured: `VISION_URL` (`:8082` on `agx-orin`), `STT_URL` (`:8001` on `orin-nano`), `TTS_URL` (`:8880` on `orin-nano`), `RAG_URL` (`:8002` on `agx-orin`), and `MAPPER_URL` (`:8003` on `orin-nano`).

### Infrastructure Profile (`profile_infra.yaml`)

The `profile_infra.yaml` file declares each node's defined roles, services, and hardware specs. Key entries:

- **`agx-orin`** — roles: `tier-2-deep-strategist`, `edge-ai-worker`. Services: `qdrant` (`:6333`), `raphael-rag` (`:8002`), `llama-server` (`:8080`). Loaded model: `Qwen4-35B-A3B-UD-IQ4_XS`.
- **`maynard-Z170N-Gaming-5`** — roles: `tier-1-fast-tactician`, `bare-metal-inference`. Hardware: Intel i7-6700K, NVIDIA GTX 1080 Ti. Service: `llama-server` (`:8080`). Loaded model: `qwen2.5-coder-7b`.
- **`orin-nano`** — hosts the triage router and edge services.

The profile tracks **drift** between defined intent and detected reality (e.g., `agx-orin` currently shows `drift: present` with status `unreachable`).

### Extra LLM Nodes

`config.py` supports an `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects) for dynamically adding inference backends beyond the core three tiers.

## 3. Deployment & Wiring

### systemd Service (Tier-1 Example)

The Ansible playbook `tune-z170n-coder.yml` manages the Tier-1 `llama-server` systemd unit:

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
```

Key flags: `--n-gpu-layers 99` offloads all layers to GPU, `--cache-type-k q8_0` / `--cache-type-v q8_0` quantize KV cache to save VRAM, `-fa on` enables Flash Attention, and `--parallel 1` limits concurrent requests. The playbook uses a handler (`Restart llama-server`) with `

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:42 AM EST.*
