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

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`), and handles token generation with full GPU offload. It listens on port `8085` across all interfaces so any node on the LAN can reach it.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, restarts automatically on failure (5-second cooldown), and runs under the unprivileged `maynard` user. It sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and CUDA libraries so the binary can find its shared dependencies.

### Tier-0 Sidecar Services (Co-located on Orin Nano)

The same Orin Nano also hosts sensory and voice sidecars deployed by `migrate-tier0-to-orin-nano.yml`:

- **STT (Speech-to-Text)** — `faster-whisper` small.en model on port `8001`
- **TTS (Text-to-Speech)** — Kokoro-82M ONNX model on port `8880`
- **Qdrant Vector DB** — on port `6333`
- **RAG API** — on port `8002`

These share the node's NVMe storage and GPU but run in isolated Python venvs and separate processes.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package from `agx-orin`:** Archives `/opt/llama.cpp/build/bin` into a tarball and fetches it to the control plane.
2. **Deploy to `orin-nano`:**
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories.
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads the Qwen2.5-3B Q4_K_M GGUF from Hugging Face (300 s timeout).
   - Writes the `raphael-router.service` systemd unit.
   - Enables and starts the service; a handler restarts it if the unit file changes.

### Request Routing Flow (lab-runner/web.py)

The `lab-runner` classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`) and routes accordingly:

- **CHAT tier** → health-checks `ROUTER_URL` (port `8085` on Orin Nano). If healthy, sends the request to Qwen2.5-3B with `max_tokens: 1024`.
- **CODE tier** → falls back to `z170n` running `qwen2.5-coder-7b`.
- **STRATEGY tier** → routes to the main model on port `8080` with optional "think" mode (unless `@nothink` is present).

If the router health-check fails, CHAT requests degrade gracefully to the CODE path.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| Tier-0 Router (llama-server) | `8085` | HTTP (OpenAI-compat) |
| STT Sidecar | `8001` | HTTP (multipart) |
| TTS Sidecar | `8880` | HTTP |
| Qdrant | `6333` | HTTP/gRPC |
| RAG API | `8002` | HTTP |

### Data Flow Summary

```
User Prompt → lab-runner classify_tier()
  ├─ CHAT → orin-nano:8085 (Qwen2.5-3B router)
  ├─ CODE → z170n (Qwen2.5-Coder-7B)
  └─ STRATEGY → orin-nano:8080 (main model)
```

The router's fast inference (3B params, full GPU offload, 8K context) keeps latency low enough for real-time triage while the heavier models handle complex code generation and strategic reasoning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file optimized for CPU/GPU inference. |
| **Q4_K_M** | 4-bit K-quant Medium | A quantization scheme that compresses model weights to ~4 bits per parameter, reducing memory from ~6 GB (FP16) to ~2 GB while retaining most quality. |
| **LLM** | Large Language Model | The core AI component; here a 3B-parameter model acts as a fast triage layer. |
| **STT** | Speech-to-Text | Converts voice input to text using Whisper; deployed as a sidecar on the same node. |
| **TTS** | Text-to-Speech | Converts text responses to audio using Kokoro-82M; enables voice output. |
| **RAG** | Retrieval-Augmented Generation | Combines LLM generation with vector-store lookups (Qdrant) to ground answers in homelab documentation. |
| **KV-cache** | Key-Value Cache | Stores attention key/value tensors during inference; the 8192-token context window determines how much KV-cache memory is needed. |
| **GPU offload** | — | Running all transformer layers on GPU

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:22 PM EST.*
