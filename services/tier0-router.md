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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`), and handles token generation with full GPU offload (`--n-gpu-layers 99`).

### The Tier-0 Sidecar Stack

Deployed alongside the router on the same Orin Nano node via `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text)** — `faster-whisper` `small.en` model on port `8001`, with a homelab vocabulary prompt for domain-specific terms
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port `8880`, with custom DSP parameters for voice shaping
- **RAG (Retrieval-Augmented Generation)** — Qdrant vector store on port `6333` + RAG API on port `8002`

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (deploy_tier0_router.yml)

1. **Package** — Ansible archives `/opt/llama.cpp/build/bin` on `agx-orin`, fetches the tarball to the control plane
2. **Unarchive** — Binaries are extracted to `/opt/llama.cpp/build/` on `orin-nano`
3. **Download model** — Q4_K_M GGUF pulled from Hugging Face to `/opt/models/`
4. **Install systemd unit** — `raphael-router.service` written to `/etc/systemd/system/`
5. **Enable & start** — Service is daemon-reloaded, enabled, and started

### Systemd Unit Details

```ini
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 \
  --ctx-size 8192 --n-gpu-layers 99
```

- `Restart=always`, `RestartSec=5` — auto-recovery on crash
- `LD_LIBRARY_PATH` includes CUDA libs for GPU acceleration

### Request Routing Logic (lab-runner/web.py)

The `lab-runner` classifies incoming prompts into tiers:

- **CHAT** → tries `ROUTER_URL` (port `8085`) with health check; falls back to CODE tier if unavailable
- **CODE** → routes to `z170n` running `qwen2.5-coder-7b`
- **STRATEGY** → routes to `ai-master` on port `8080` (with optional `@nothink` toggle)

### Port Map on Orin Nano

| Service | Port |
|---------|------|
| Router LLM | `8085` |
| STT (Whisper) | `8001` |
| TTS (Kokoro) | `8880` |
| Qdrant | `6333` |
| RAG API | `8002` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, enabling 3B params to run on edge hardware |
| **LLM** | Large Language Model | The core AI capability; here a lightweight 3B model handles fast triage |
| **STT** | Speech-to-Text | Converts voice input to text using Whisper; enables voice-driven homelab interaction |
| **TTS** | Text-to-Speech | Converts text responses to audio via Kokoro-82M; gives the assistant a voice |
| **RAG** | Retrieval-Augmented Generation | Combines LLM responses with vector-searched context from Qdrant for grounded answers |
| **GPU** | Graphics Processing Unit | The Orin Nano's GPU accelerates inference via full layer offload (`--n-gpu-layers 99`) |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; `LD_LIBRARY_PATH` points to CUDA libs for llama.cpp |
| **API** | Application Programming Interface | The OpenAI-compatible HTTP interface exposed by llama-server |
| **DSP** | Digital Signal Processing | Applied to TTS output (pitch, reverb taps) to shape the "Great Sage" voice character |
| **ONNX** | Open Neural Network Exchange | Portable model format for Kokoro TTS, enabling efficient CPU/GPU inference |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values during generation; the 8192-token context window determines cache size |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy_tier0_router.yml`) define the entire deployment declaratively |
| **SM87** | Streaming Multiprocessor architecture gen | The ARM64 GPU compute capability of the Orin Nano; binaries are compiled specifically for this target |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:27 AM EST.*
