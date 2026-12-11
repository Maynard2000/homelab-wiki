# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Node | Role |
|------|------|
| `orin-nano` (`192.168.1.116`) | Tier-0 router host |
| `agx-orin` | Binary source (ARM64 SM87) |

> **Note:** The `agx-orin` serves as the build machine whose precompiled ARM64 SM87 `llama-server` binaries are packaged and shipped to `orin-nano` for deployment. The `lab-runner` config defaults `ORIN_NANO_HOST` to `192.168.1.116`.

| Component | Detail |
|-----------|--------|
| **Model** | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Model Source** | Hugging Face (`Qwen/Qwen2.5-3B-Instruct-GGUF`) |
| **Inference Engine** | `llama-server` (precompiled ARM64 SM87) |
| **Listen Port** | `8085` (all interfaces, `0.0.0.0`) |
| **Context Window** | 8192 tokens |
| **GPU Layers** | 99 (full offload) |
| **Systemd Unit** | `raphael-router.service` |
| **User** | `maynard` |
| **Binary Path** | `/opt/llama.cpp/build/bin/llama-server` |
| **Model Path** | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

---

## 2. What Each Component Does in Plain English

### The Router LLM (Qwen2.5-3B)

A 3-billion-parameter instruction-tuned language model, quantized to 4-bit (Q4_K_M) to fit comfortably in the Orin Nano's memory budget while still delivering useful reasoning. It answers: *"What should we do with this request?"* — routing tasks to the appropriate downstream service.

### llama-server

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`), and handles token generation with full GPU offload. The `--n-gpu-layers 99` flag pushes all transformer layers onto the Orin Nano's integrated GPU for maximum throughput.

### The Tiering Logic (lab-runner)

The `lab-runner` web application classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`) and selects the appropriate backend:

- **CHAT** → tries the Tier-0 Router at `http://192.168.1.116:8085/v1` (health-checked first; falls back to CODE tier if unreachable)
- **CODE** → routes to `z170n` running `qwen2.5-coder-7b`
- **STRATEGY** → routes to the main model at `http://<orin-host>:8080/v1`

This means the Tier-0 Router is the **first stop** for casual conversation — fast, cheap, and always available on the edge node.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (Ansible Playbook: `deploy_tier0_router.yml`)

The playbook executes in two phases:

1. **Package phase** (on `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the Ansible control plane.
2. **Deploy phase** (on `orin-nano`):
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories
   - Unarchives the precompiled ARM64 SM87 binaries
   - Downloads the Qwen2.5-3B GGUF model from Hugging Face
   - Writes and enables `raphael-router.service`

### Systemd Unit (`raphael-router.service`)

```ini
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 \
  --ctx-size 8192 --n-gpu-layers 99
```

- **Restart policy:** `always` with 5-second delay
- **Environment:** `LD_LIBRARY_PATH` includes the llama.cpp build bin and CUDA libs
- **Wanted by:** `multi-user.target` (starts on boot)

### Data Flow

```
User Request → lab-runner (classify_tier)
  → CHAT tier? → health check :8085/health
    → OK → Qwen2.5-3B Router (port 8085)
    → FAIL → fall through to CODE tier
  → CODE tier → z170n (qwen2.5-coder-7b)
  → STRATEGY tier → main model (port 8080)
```

### Co-located Sidecars on Orin Nano

The `migrate-tier0-to-orin-nano.yml` playbook deploys additional Tier-0 services alongside the router:

| Service | Port |
|---------|------|
| STT (faster-whisper) | `8001` |
| TTS (Kokoro-82M) | `8880` |
| Qdrant (vector DB) | `6333` |
| RAG API | `8002` |

These share the Orin Nano's NVMe storage and Python venv at `/opt/raphael-multimodal/venv`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, enabling 3B params to run in limited VRAM |
| **LLM** | Large Language Model | The core AI component; here a 3B-param model for fast triage |
| **API** | Application Programming Interface | The OpenAI-compatible HTTP interface exposed by llama-server |
| **GPU** | Graphics Processing Unit | The Orin Nano's integrated GPU handles all 99 transformer layers for speed |
| **VRAM** | Video RAM | Memory on the GPU; quantization ensures the model fits |
| **STT** | Speech-to-Text | Co-located sidecar using faster-whisper for voice input |
| **TTS** | Text-to-Speech | Co-located sidecar using Kokoro-82M for voice output |
| **RAG** | Retrieval-Augmented Generation | Pattern where the LLM queries a vector DB for context before answering |
| **KV-cache** | Key-Value Cache | In-memory storage of attention keys/values during inference; the 8192 context window determines cache size |
| **IaC** | Infrastructure as Code | Ansible playbooks that automate deployment of the router and sidecars |
| **SM87** | Streaming Multiprocessor architecture 8.7 | The CUDA compute capability of the Orin Nano's GPU; binaries must be compiled for this target |
| **NVMe** | Non-Volatile Memory

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:12 AM EST.*
