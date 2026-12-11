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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible `/v1/chat/completions` endpoint, and handles token generation with full GPU offload. The `--n-gpu-layers 99` flag pushes all transformer layers onto the Orin Nano's integrated GPU for maximum throughput.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, restarts automatically on failure (5-second backoff), and runs under the unprivileged `maynard` user. It sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and CUDA libraries so the binary can find its shared objects.

### Tier-0 Sidecar Services (co-located on Orin Nano)

The same `orin-nano` node also hosts sensory and voice sidecars deployed by `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text)** — `faster-whisper` small.en model on port `8001`
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port `8880`
- **RAG API** — Qdrant vector store on port `6333`, API on port `8002`

These share the node's NVMe storage and GPU but run in isolated Python venvs and separate processes.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package from `agx-orin`:** Archives `/opt/llama.cpp/build/bin` into a tarball and fetches it to the Ansible control plane.
2. **Deploy to `orin-nano`:**
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories.
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads the Qwen2.5-3B Q4_K_M GGUF from Hugging Face (300s timeout).
   - Writes the `raphael-router.service` systemd unit file.
   - Enables and starts the service.

### Request Routing Flow (lab-runner/web.py)

The `lab-runner` classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`) and routes accordingly:

- **CHAT tier** → health-checks `ROUTER_URL` (port `8085` on `orin-nano`); if healthy, sends to Qwen2.5-3B router with `max_tokens: 1024`.
- **CODE tier** → falls back to `z170n` running Qwen2.5-Coder-7B.
- **STRATEGY tier** → routes to the main model on port `8080`.

If the router health-check fails, CHAT requests degrade gracefully to the CODE path.

### Port Map on Orin Nano

| Service | Port |
|---------|------|
| Tier-0 Router (llama-server) | `8085` |
| STT (faster-whisper) | `8001` |
| TTS (Kokoro) | `8880` |
| Qdrant (vector DB) | `6333` |
| RAG API | `8002` |

### Data Flow Summary

```
User Request → lab-runner classify_tier()
  → CHAT: orin-nano:8085 (Qwen2.5-3B router)
  → CODE: z170n (Qwen2.5-Coder-7B)
  → STRATEGY: orin-nano:8080 (main model)
```

Voice requests hit STT on `:8001`, get transcribed, then flow through the same tier classification. Responses can be spoken back via TTS on `:8880`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme that compresses the model to ~4 bits per weight, enabling 3B params to fit in limited VRAM |
| **LLM** | Large Language Model | The core AI component; here a 3B-param model acts as a fast triage router |
| **STT** | Speech-to-Text | Converts voice input to text using faster-whisper on the same node |
| **TTS** | Text-to-Speech | Converts text responses to audio via Kokoro-82M ONNX model |
| **RAG** | Retrieval-Augmented Generation | Gives the LLM access to private knowledge via Qdrant vector search |
| **GPU** | Graphics Processing Unit | The Orin Nano's integrated GPU handles all transformer layers (`--n-gpu-layers 99`) |
| **NVMe** | Non-Volatile Memory Express | High-speed storage on Orin Nano where models and sidecar data live |
| **SM87** | Streaming Multiprocessor Architecture 8.7 | The CUDA compute capability of the Orin Nano's GPU; binaries must be compiled for this target |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy_tier0_router.yml`) make

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:45 PM EST.*
