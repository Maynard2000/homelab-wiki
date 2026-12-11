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

The inference engine from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`), and handles token generation with full GPU offload (`--n-gpu-layers 99`). It binds to `0.0.0.0:8085` so any node on the LAN can reach it.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, restarts on failure (`Restart=always`, `RestartSec=5`), and runs under the `maynard` user with the correct `LD_LIBRARY_PATH` pointing to both the llama.cpp build directory and `/usr/local/cuda/lib64`.

### Tier-0 Sidecar Stack (co-located on Orin Nano)

The same Orin Nano also hosts sensory and voice sidecars deployed via `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text):** `faster-whisper` with `small.en` model on port `8001`
- **TTS (Text-to-Speech):** Kokoro-82M ONNX model on port `8880`
- **RAG API:** Qdrant vector store on port `6333`, RAG API on port `8002`

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (deploy_tier0_router.yml)

1. **Build on `agx-orin`:** Archive `/opt/llama.cpp/build/bin` → `/tmp/llama-bin-orin.tar.gz`
2. **Fetch to control plane:** `ansible.builtin.fetch` pulls the tarball locally
3. **Unarchive on `orin-nano`:** Extract binaries into `/opt/llama.cpp/build/`
4. **Download model:** `get_url` pulls the Q4_K_M GGUF from Hugging Face into `/opt/models/`
5. **Install systemd unit:** Write `raphael-router.service` to `/etc/systemd/system/`
6. **Enable & start:** `daemon_reload`, `enabled: true`, `state: started`

### Request Routing Logic (lab-runner/web.py)

The `lab-runner` classifies incoming prompts into tiers:

- **CHAT** → health-check `ROUTER_URL` (port `8085`) → use Qwen2.5-3B on Orin Nano
- **CODE** → health-check `Z170N_LLM_URL` → use Qwen2.5-Coder-7B on z170n
- **STRATEGY** → route to the larger model on `orin-nano:8080`

If the Tier-0 router is unreachable, CHAT requests fall back to CODE tier.

### Port Map on Orin Nano (`192.168.1.116`)

| Service | Port |
|---------|------|
| Tier-0 Router (llama-server) | `8085` |
| STT (faster-whisper) | `8001` |
| TTS (Kokoro) | `8880` |
| Qdrant | `6333` |
| RAG API | `8002` |
| Larger model (strategy) | `8080` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, enabling 3B params to run in limited VRAM |
| **LLM** | Large Language Model | The core AI capability; here a small 3B model acts as a fast triage router |
| **STT** | Speech-to-Text | Converts voice input to text using faster-whisper on the same Orin Nano |
| **TTS** | Text-to-Speech | Generates spoken responses using Kokoro-82M ONNX model |
| **RAG** | Retrieval-Augmented Generation | Gives the LLM access to homelab knowledge via Qdrant vector search |
| **GPU** | Graphics Processing Unit | Full offload (`--n-gpu-layers 99`) means all layers run on the Orin's integrated GPU |
| **VRAM** | Video RAM | The constrained memory budget that motivates quantization |
| **API** | Application Programming Interface | The OpenAI-compatible HTTP interface exposed by llama-server |
| **GGUF** | — | Single-file model packaging that simplifies deployment |
| **SM87** | Streaming Multiprocessor architecture 8.7 | The CUDA compute capability of the Orin Nano's GPU; binaries must be compiled for this target |
| **IaC** | Infrastructure as Code | The Ansible playbooks (`deploy_tier0_router.yml`) that automate full deployment |
| **KV-cache** | Key-Value Cache | GPU memory used to store attention keys/values; the 8192-token context window determines how much KV-cache is needed |
| **ONNX** | Open Neural Network Exchange | Portable model format used for the Kokoro TTS model |
| **DSP** | Digital Signal Processing | Post-processing filters (pitch, reverb) applied to TTS output for the "Great Sage"

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:56 AM EST.*
