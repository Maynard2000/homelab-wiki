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

- **`@`-mention overrides** take absolute priority. `@router` or `@3b` forces `CHAT`; `@14b` or `@tactician` forces `CODE`; `@32b`, `@35b`, `@strategist`, or `@think` forces `STRATEGY`.
- **Strategy triggers** include keywords like `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, and `systemd`.
- **Tool triggers** (e.g., `hardware`, `status`, `restart`, `deploy`, `git`, `gpu`) route to `CODE`.
- **Short prompts** (≤4 words) with no known target keywords default to `CHAT`.
- **Fallback**: if all heuristics are ambiguous, the 3B model is queried with a strict system prompt requiring a single-word answer. If the model call times out or fails, the default is `CODE`.

## 2. Configuration & Components

### Environment Variables (`config.py`)

All endpoint URLs and model paths are driven by environment variables with sensible defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 triage endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 coder endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 strategist endpoint |
| `VISION_URL` | `http://agx-orin.home:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Model identifiers are also configurable: `ORIN_NANO_MODEL` points to the Qwen2.5-3B GGUF file, `Z170N_MODEL` defaults to `qwen2.5-coder-7b`, and `ORIN_MODEL` references the Qwen4-35B-A3B multi-part GGUF.

### Tier-1 systemd Service (Z170N)

The `tune-z170n-coder.yml` Ansible playbook manages the `llama-server` systemd unit on the GTX 1080 Ti host. Key flags:

- `--n-gpu-layers 99` — offload all layers to GPU (11 GB VRAM).
- `--ctx-size {{ ctx_size }}` — configurable context window (24,576 tokens per README).
- `--parallel 1` — single concurrent request to avoid VRAM pressure.
- `--jinja` with `--chat-template-file` — Jinja2-based chat template for correct tokenization.
- `--cache-type-k q8_0 --cache-type-v q8_0` — quantized KV cache to reduce memory footprint.
- `-fa on` — Flash Attention enabled for faster inference.
- `--alias qwen2.5-coder-14b` — model alias reported via the API.
- `Restart=always` / `RestartSec=5` — automatic recovery on crash.

### Tier-2 Services (AGX Orin)

Per `profile_infra.yaml`, `agx-orin` runs:

- **`llama-server`** on port `8080` — the 35B deep strategist model.
- **`qdrant`** on port `6333` — vector database for RAG.
- **`raphael-rag`** on port `8002` — RAG retrieval-augmented generation service.
- **Vision model** on port `8082` — on-demand `Qwen2.5-VL-7B` via systemd socket activation.

### Extra LLM Nodes

The `get_extra_llm_nodes()` function in `config.py` reads the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic registration of additional inference backends without code changes.

## 3. Deployment & Wiring

### Ports at a Glance

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | `8085` | Triage router |
| `orin-nano` | `8001` | STT (speech-to-text) |
| `orin-nano` | `8880` | TTS (text-to-speech) |
| `orin-nano` | `8003` | Mapper service |
| `z170n` | `8080` | Tier-1 llama-server |
| `agx-orin` | `8080` | Tier-2 llama-server |
| `agx-orin` | `8082` | Vision model (on-demand) |
| `agx-orin` | `6333` | Qdrant vector DB |
| `agx-orin` | `8002` | Raphael RAG |

### Ansible Playbooks

-

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:40 PM EST.*
