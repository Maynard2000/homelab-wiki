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

- **Explicit mentions:** `@router`/`@3b` → CHAT; `@14b`/`@tactician` → CODE; `@32b`/`@35b`/`@strategist`/`@think` → STRATEGY.
- **Strategy keywords:** "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd".
- **Short-prompt CHAT:** ≤4 words with no known target host or file extension → CHAT.
- **Tool/CODE keywords:** "hardware", "status", "health", "restart", "deploy", "git", "service", "gpu", "log", "wiki", "rag", etc.
- **Fallback:** 3B model call with strict single-word system prompt; if timeout or error, defaults to STRATEGY if strategy keywords present, otherwise CODE.

## 2. Configuration & Components

### Model Paths & Environment Variables

All model identifiers and host URLs are managed through `config.py` with `.env` overrides:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model alias |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Triage router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |

### llama-server Configuration

Each tier runs `llama-server` with optimized parameters for its hardware class:

**Tier-1 (`maynard-Z170N-Gaming-5`):**
- Model: `qwen2.5-coder-7b` (detected running on `:8080`)
- GPU layers: `--n-gpu-layers 99` (full offload to GTX 1080 Ti)
- Context: `--ctx-size 24576`
- KV cache: `--cache-type-k q8_0 --cache-type-v q8_0`
- Flash Attention: `-fa on`
- Parallel: `--parallel 1`
- Template: `--jinja --chat-template-file {{ template_path }}`

**Tier-2 (`agx-orin`):**
- Model: `Qwen4-35B-A3B-UD-IQ4_XS` (detected loaded on `:8080`)
- Hardware: NVIDIA Jetson AGX Orin (32 GB unified RAM)
- Context: `24,576` tokens
- KV cache: `q8_0` quantization
- Flash Attention enabled
- Parallel: `1`

**Tier-0 (`orin-nano`):**
- Model: `Qwen2.5-3B-Instruct` (Q4_K_M quantization)
- Role: Lightweight triage and simple conversational responses
- Router service: Port `8085`

### Additional Services on `agx-orin`

- **Vision (`:8082`):** On-demand `Qwen2.5-VL-7B` via systemd socket activation.
- **RAG (`:8002`):** `raphael-rag.service` for retrieval-augmented generation.
- **Qdrant (`:6333`):** Vector database for semantic search.

## 3. Deployment & Wiring

### Systemd Service Template

All `llama-server` instances run as systemd services with automatic restart:

```ini
[Unit]
Description=llama-server inference backend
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
  --alias {{ model_alias }}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Ansible Playbooks

Deployment is managed through Ansible playbooks in `homelab-iac/playbooks/`:

- **`z170n.yml`:** Configures Tier-1 on `maynard-Z170N-Gaming-5`.
- **`tune-z170n-coder.yml`:** Optimizes Tier-1 for coding tasks with Qwen2.5-Coder-14B (future upgrade path).

Playbooks use handlers to restart services after configuration changes:

```yaml
handlers:
  - name: Restart llama-server

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:14 PM EST.*
