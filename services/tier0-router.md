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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file into GPU memory and exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`) so any client using the OpenAI Python SDK can talk to it without custom code.

### raphael-router.service

A systemd unit that keeps `llama-server` alive. It sets `LD_LIBRARY_PATH` to include the llama.cpp build directory and CUDA libraries, restarts on failure after 5 seconds, and starts at boot via `multi-user.target`.

### Tier-0 Sidecar Services (co-located on Orin Nano)

The same `orin-nano` node also hosts three companion services deployed by the `migrate-tier0-to-orin-nano.yml` playbook:

- **STT (Speech-to-Text)** — `faster-whisper` small.en model on port `8001`, transcribes audio with a homelab vocabulary prompt
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port `8880`, with custom DSP parameters for voice shaping
- **RAG (Retrieval-Augmented Generation)** — Qdrant vector store on port `6333` with a RAG API on port `8002`

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

1. **Build on `agx-orin`** — Ansible archives `/opt/llama.cpp/build/bin` into a tarball and fetches it to the control plane.
2. **Unarchive on `orin-nano`** — The tarball is extracted into `/opt/llama.cpp/build/` under user `maynard`.
3. **Download model** — The Q4_K_M GGUF file is pulled from Hugging Face into `/opt/models/`.
4. **Install systemd unit** — `raphael-router.service` is written to `/etc/systemd/system/`, then enabled and started.

### Request Routing Flow (lab-runner/web.py)

The `lab-runner` classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`):

- **CHAT** → Health-checks `ROUTER_URL` (port `8085` on `orin-nano`). If healthy, sends the request to the Qwen2.5-3B router with `max_tokens: 1024`.
- **CODE** → Falls back to `z170n` running Qwen2.5-Coder-7B.
- **STRATEGY** → Routes to the main model on port `8080` of `orin-nano`, with optional "think" mode.

If the router health-check fails, CHAT requests degrade to the CODE path.

### Key Ports on Orin Nano

| Service | Port |
|---------|------|
| Tier-0 Router (llama-server) | `8085` |
| STT (faster-whisper) | `8001` |
| RAG API | `8002` |
| TTS (Kokoro) | `8880` |
| Qdrant Vector DB | `6333` |
| Main LLM (port 8080) | `8080` |

### Environment Variables (lab-runner/config.py)

- `ORIN_NANO_HOST` — defaults to `192.168.1.116`
- `ROUTER_URL` — constructed as `http://{ORIN_NANO_HOST}:8085/v1`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, enabling inference on memory-constrained edge devices like the Orin Nano |
| **LLM** | Large Language Model | The core AI capability; here a 3B-parameter model handles fast triage |
| **STT** | Speech-to-Text | Converts voice input to text using faster-whisper on the same node |
| **TTS** | Text-to-Speech | Generates spoken responses using Kokoro-82M ONNX |
| **RAG** | Retrieval-Augmented Generation | Augments LLM responses with relevant documents from a vector store (Qdrant) |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values during inference; the 8192-token context window determines how much KV-cache is needed |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing the TTS model to run efficiently on ARM hardware |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; `LD_LIBRARY_PATH` includes CUDA libs for GPU-accelerated inference |
| **GGUF** | — | Single-file model packaging that simplifies deployment (no separate tokenizer/config files) |
| **SM87** | Streaming Multiprocessor architecture 8.7 | The specific GPU compute capability of the Orin Nano's GPU; binaries must be compiled for this target |
| **IaC** | Infrastructure as Code | The entire deployment is automated via Ansible playbooks — no manual SSH configuration |
| **API** | Application Programming Interface | The OpenAI-compatible

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:15 PM EST.*
