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

| Priority | Rule | Result |
|----------|------|--------|
| 1 | `@router` or `@3b` mention | `CHAT` |
| 2 | `@14b` or `@tactician` mention | `CODE` |
| 3 | `@32b`, `@35b`, `@strategist`, `@think`, or ≥601 chars | `STRATEGY` |
| 4 | Strategy keywords (architect, refactor, playbook…) | `STRATEGY` |
| 5 | ≤4 words with no known targets | `CHAT` |
| 6 | Tool keywords (status, deploy, git, gpu…) | `CODE` |
| 7 | Fallback: 3B model classification call | Model decides |
| 8 | Default fallback | `CODE` |

### Supporting Services on `agx-orin`

Beyond the primary LLM, `agx-orin` hosts additional AI services:

| Service | Port | Unit |
|---------|------|------|
| llama-server (Tier-2) | `8080` | `llama-server.service` |
| Raphael RAG | `8002` | `raphael-rag.service` |
| Qdrant vector DB | `6333` | `qdrant.service` |
| Vision (on-demand) | `8082` | socket-activated |

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoints are configured via environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 LLM |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 LLM |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

Model paths are also configurable:

- **Tier-0:** `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1:** `qwen2.5-coder-7b` (alias)
- **Tier-2:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes for dynamic scaling.

### llama-server Flags (Tier-1 Example)

The Ansible playbook for the Z170N node (`tune-z170n-coder.yml`) reveals the canonical flag set:

```
--n-gpu-layers 99    # offload all layers to GPU
--ctx-size {{ ctx_size }}
--parallel 1         # single concurrent request
--jinja              # use Jinja chat template
--chat-template-file {{ template_path }}
--cache-type-k q8_0  # 8-bit quantized KV cache
--cache-type-v q8_0
-fa on               # Flash Attention enabled
--alias qwen2.5-coder-14b
```

Key design choices: `--parallel 1` prevents VRAM contention on the 1080 Ti's 11 GB; `q8_0` KV cache quantization halves memory vs. FP16; Flash Attention (`-fa on`) reduces attention computation overhead.

## 3. Deployment & Wiring

### Systemd Service Pattern

Each `llama-server` instance runs as a systemd service (`Type=simple`, `Restart=always`, `RestartSec=5`, `WantedBy=multi-user.target`). The service unit is templated via Ansible with variables for `service_user`, `llama_bin`, `model_path`, `bind_host`, `bind_port`, `ctx_size`, and `template_path`.

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `z170n.yml` | `maynard-Z170N-Gaming-5` | Deploy Tier-1 llama-server |
| `tune-z170n-coder.yml` | `maynard-Z170N-Gaming-5` | Tune/restart with optimized flags |

Both playbooks use a `notify: Restart llama-server` handler that triggers `daemon_reload: true` and `state: restarted` on the systemd unit.

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:42 PM EST.*
