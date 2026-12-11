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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible `/v1/chat/completions` endpoint, and handles token generation with full GPU offload (`--n-gpu-layers 99`). The `--ctx-size 8192` flag sets the maximum context window to 8192 tokens.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, restarts automatically on failure (`Restart=always`, `RestartSec=5`), and runs under the `maynard` user with the correct `LD_LIBRARY_PATH` pointing to both the llama.cpp build directory and CUDA libraries.

### Tier-0 Sidecar Services (Co-located on Orin Nano)

The Orin Nano also hosts several companion services deployed via `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text)** — `faster-whisper` with `small.en` model on port `8001`, with a custom homelab vocabulary prompt for accurate transcription of technical terms.
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port `8880`, with custom DSP parameters for voice shaping.
- **RAG (Retrieval-Augmented Generation)** — Qdrant vector database on port `6333` with a RAG API server on port `8002`, backed by local NVMe storage at `/opt/raphael-rag/`.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package phase** (on `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
2. **Deploy phase** (on `orin-nano`): Unarchives the binaries, downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the systemd unit file, and enables/starts the service.

### Request Routing Flow

The `lab-runner` application (`web.py`) implements a tier-classification system:

- **CHAT tier** → Routes to the Tier-0 Router at `http://192.168.1.116:8085/v1` (Qwen2.5-3B). A health check (`/health`) is performed first; if the router is down, the request falls back to CODE tier.
- **CODE tier** → Routes to `z170n` running Qwen2.5-Coder-7B.
- **STRATEGY tier** → Routes to the main model at `http://192.168.1.116:8080/v1` with thinking enabled (unless `@nothink` is specified).

### Port Map on Orin Nano

| Service | Port |
|---------|------|
| Tier-0 Router (llama-server) | `8085` |
| STT (faster-whisper) | `8001` |
| RAG API | `8002` |
| TTS (Kokoro) | `8880` |
| Qdrant | `6333` |

### Data Flow Summary

```
User Request → lab-runner (classify_tier)
  → CHAT: health-check :8085 → Qwen2.5-3B router response
  → CODE: health-check z170n → Qwen2.5-Coder-7B
  → STRATEGY: :8080 main model (with thinking)
```

The router model's role is lightweight triage — it handles casual conversation and quick queries without engaging heavier compute resources on other nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file optimized for CPU/GPU inference. |
| **Q4_K_M** | 4-bit K-quant Medium | A quantization scheme that compresses model weights to ~4 bits per parameter, reducing memory usage by ~4× while preserving reasonable quality — critical for fitting a 3B model on the Orin Nano's limited VRAM. |
| **LLM** | Large Language Model | The category of AI model powering the router; here a 3B-parameter model handles fast triage. |
| **STT** | Speech-to-Text | Converts audio input to text; the Orin Nano runs `faster-whisper` for local transcription without cloud dependency. |
| **TTS** | Text-to-Speech | Converts text output to spoken audio; Kokoro-82M provides local voice synthesis on the same node. |
| **RAG** | Retrieval-Augmented Generation | Enhances LLM responses by retrieving relevant documents from a vector store (Qdrant) before generation — keeps answers grounded in homelab documentation. |
| **API** | Application Programming Interface | The HTTP interface layer that allows other services to communicate with the router and sidecars. |
| **GPU** | Graphics Processing Unit | The Orin Nano's GPU handles full model offload (`--n-gpu-layers 99`), enabling fast inference that a CPU alone could not achieve. |
| **VRAM** | Video RAM |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:30 PM EST.*
