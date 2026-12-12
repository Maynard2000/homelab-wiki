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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`), and handles tokenization, KV-cache management, and GPU offloading. The `--n-gpu-layers 99` flag ensures all transformer layers run on the Orin Nano's GPU rather than falling back to CPU.

### The Tier-0 Sidecar Stack

Deployed alongside the router on the same Orin Nano node via `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text):** `faster-whisper` with the `small.en` model on port `8001`. Accepts audio uploads and returns transcriptions, seeded with a homelab vocabulary prompt so it recognizes terms like "SeaweedFS," "Proxmox," and "Tailscale."
- **TTS (Text-to-Speech):** Kokoro-82M ONNX model on port `8880`, with custom DSP parameters (pitch lift, pre-emphasis, reverb taps) tuned for the "Great Sage" voice profile.
- **RAG (Retrieval-Augmented Generation):** Qdrant vector database on port `6333` with a RAG API layer on port `8002`, backed by persistent storage at `/opt/raphael-rag/qdrant_storage`.

### The Routing Logic (lab-runner)

The `lab-runner` web application classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`) and selects the appropriate backend:

- **CHAT** → tries the Tier-0 router at `http://192.168.1.116:8085/v1` (health-checked first; falls back to CODE tier if unreachable).
- **CODE** → tries the `z170n` node running `qwen2.5-coder-7b`.
- **STRATEGY** → falls through to the main LLM on port `8080` with optional "think" mode enabled.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package phase (agx-orin):** Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the Ansible control plane.
2. **Deploy phase (orin-nano):**
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories.
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads the Qwen2.5-3B GGUF model from Hugging Face (300s timeout).
   - Writes and enables `raphael-router.service` systemd unit.

### Systemd Unit Details

The `raphael-router.service` unit:

- Runs as user `maynard` with `Restart=always` and `RestartSec=5`.
- Sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64` for GPU access.
- Starts `llama-server` with flags: `-m <model> --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`.

### Data Flow

```
User Request → lab-runner (classify_tier)
  → CHAT: health-check orin-nano:8085/health → Qwen2.5-3B router
  → CODE: health-check z170n → qwen2.5-coder-7b
  → STRATEGY: main LLM on :8080 (with think mode)
```

The router's response feeds back into the orchestration layer, which may invoke sidecars (STT, TTS, RAG) on the same Orin Nano node for multimodal or retrieval-augmented workflows.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file optimized for CPU/GPU inference. |
| **KV-cache** | Key-Value Cache | GPU memory buffer storing attention keys/values for each token; the 8192 context window determines how much KV-cache is allocated. |
| **LLM** | Large Language Model | The core AI model class powering inference on this node. |
| **RAG** | Retrieval-Augmented Generation | Pattern where the LLM consults a vector database (Qdrant) for relevant documents before answering; deployed as a sidecar on the same node. |
| **STT** | Speech-to-Text | Converts audio input to text using faster-whisper; enables voice-driven interactions with the homelab. |
| **TTS** | Text-to-Speech | Converts text responses to audio using Kokoro-82M; gives the "Great Sage" its voice output. |
| **SM87** | Streaming Multiprocessor Architecture 8.7 | The CUDA compute capability of the Orin Nano's GPU; binaries must be compiled for this target to use GPU acceleration. |
| **Q4_K_M** | 4-bit K-quant Mixed | A quantization scheme that compresses model weights to ~4 bits per parameter, reducing memory usage while preserving quality. |
| **GGUF** | GPT-Generated

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:29 PM EST.*
