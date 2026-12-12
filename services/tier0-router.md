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

### The Tiering Logic (lab-runner)

The `lab-runner` application on the control plane classifies every incoming prompt into a tier (`CHAT`, `CODE`, or `STRATEGY`) via `classify_tier()`. For `CHAT`-tier prompts, it health-checks the router at `http://192.168.1.116:8085/health` and, if healthy, sends the request to the router model. If the router is down, it falls back to the `CODE` tier path (z170n). For `STRATEGY` tier, it routes to the larger model on port `8080`.

### Tier-0 Sidecars (co-located on Orin Nano)

The same `orin-nano` node also hosts three additional services deployed by `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text)** — `faster-whisper` small.en model on port `8001`, transcribing audio with a homelab-specific vocabulary prompt.
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port `8880`, with custom DSP parameters for voice shaping.
- **RAG (Retrieval-Augmented Generation)** — Qdrant vector store on port `6333` with a RAG API server on port `8002`, backed by `/opt/raphael-rag/qdrant_storage`.

All sidecars run inside a shared Python venv at `/opt/raphael-multimodal/venv`.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package phase** (on `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
2. **Deploy phase** (on `orin-nano`):
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories.
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads the Qwen2.5-3B Q4_K_M GGUF from Hugging Face.
   - Writes and enables `raphael-router.service` systemd unit.

### Systemd Unit Details

The `raphael-router.service` unit:

- Runs as user `maynard` with `Restart=always` and `RestartSec=5`.
- Sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64` for CUDA access.
- Starts `llama-server` with flags: `-m <model> --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`.

### Request Flow

```
User Prompt → lab-runner classify_tier()
  ├─ CHAT  → health check :8085 → Qwen2.5-3B Router (orin-nano)
  ├─ CODE  → health check z170n → Qwen2.5-Coder-7B (z170n)
  └─ STRATEGY → :8080 → Larger model (ai-master)
```

The router model's output determines which downstream service handles the full response. This keeps latency low for simple queries while reserving expensive compute for complex tasks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, enabling 3B params to run in limited VRAM |
| **LLM** | Large Language Model | The core AI component; here a 3B-param model handles fast triage |
| **RAG** | Retrieval-Augmented Generation | Sidecar on Orin Nano that retrieves relevant documents before generation, improving factual accuracy |
| **STT** | Speech-to-Text | Converts voice input to text using faster-whisper on port 8001 |
| **TTS** | Text-to-Speech | Converts text responses to audio via Kokoro-82M on port 8880 |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; the router uses full GPU offload via CUDA |
| **SM87** | Streaming Multiprocessor 8.7 | The GPU architecture target for ARM64 Orin chips; binaries are compiled specifically for this |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values during inference; `--ctx-size 8192` bounds this |
| **IaC** | Infrastructure as Code | The Ansible playbooks (`deploy_tier0_router.yml`) that automate deployment reproducibly |
| **API** | Application Programming Interface | The Open

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:44 AM EST.*
