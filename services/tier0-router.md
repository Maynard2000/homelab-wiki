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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible `/v1/chat/completions` endpoint, and handles token generation with full GPU offload (`--n-gpu-layers 99`). It listens on port **8085** across all interfaces so any node on the LAN can reach it.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, restarts on failure (5-second backoff), and runs under the `maynard` user. It sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64` so the CUDA-accelerated kernels are found at runtime.

### Tier-0 Sidecar Services (co-located on Orin Nano)

The same `orin-nano` node also hosts three companion sidecars deployed by `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text)** — `faster-whisper` small.en model on port **8001**, transcribing audio with a homelab-specific vocabulary prompt.
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port **8880**, with custom DSP parameters for the "Great Sage" voice profile.
- **RAG API** — Qdrant vector store on port **6333** with a FastAPI wrapper on port **8002**, providing retrieval-augmented generation context.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package phase** (host: `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the Ansible control plane.
2. **Deploy phase** (host: `orin-nano`): Unarchives the binaries, downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the systemd unit, and enables/starts the service.

### Request Routing Flow (lab-runner/web.py)

The `lab-runner` classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`) and routes accordingly:

- **CHAT tier** → health-checks `ROUTER_URL` (port 8085 on `192.168.1.116`); if healthy, sends the request to the Tier-0 router with `max_tokens: 1024`.
- **CODE tier** → falls back to `z170n` running `qwen2.5-coder-7b`.
- **STRATEGY tier** → routes to the main model on port **8080** of `ORIN_HOST`.

If the router health-check fails, CHAT requests degrade gracefully to the CODE path.

### Key Ports on Orin Nano (`192.168.1.116`)

| Service | Port |
|---------|------|
| Tier-0 Router (llama-server) | 8085 |
| STT Sidecar | 8001 |
| TTS Sidecar | 8880 |
| Qdrant Vector DB | 6333 |
| RAG API | 8002 |

### Data Flow Summary

```
User Request → lab-runner classify_tier()
  → CHAT: orin-nano:8085 (Qwen2.5-3B router)
  → CODE: z170n (Qwen2.5-Coder-7B)
  → STRATEGY: orin-nano:8080 (main model)
```

The router's fast inference (3B params, full GPU offload, 8192-token context) makes it ideal for quick classification and lightweight chat without waking heavier models.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, reducing memory from ~6 GB to ~2 GB |
| **LLM** | Large Language Model | The core AI component; here a 3B-parameter model for fast triage |
| **STT** | Speech-to-Text | Converts voice input to text using Whisper; enables voice-driven homelab interaction |
| **TTS** | Text-to-Speech | Converts text responses to audio using Kokoro-82M; gives the assistant a voice |
| **RAG** | Retrieval-Augmented Generation | Injects relevant documents into prompts via vector search (Qdrant) to ground answers |
| **GPU** | Graphics Processing Unit | The Orin Nano's GPU handles all 99 layers of model inference for speed |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; required for GPU-accelerated inference |
| **GGUF** | GPT-Generated Unified Format | Single-file model packaging that llama.cpp loads directly |
| **API** | Application Programming Interface | The HTTP interface (OpenAI-compatible) that allows any client to query the model |
| **KV-cache** | Key-Value Cache | In-memory storage of attention keys/values during

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:09 AM EST.*
