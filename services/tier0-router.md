# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Component | Detail |
|-----------|--------|
| **Host** | `orin-nano` (ARM64, NVIDIA Jetson Orin Nano) |
| **Model** | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Model Source** | Hugging Face (`Qwen/Qwen2.5-3B-Instruct-GGUF`) |
| **Inference Engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Listen Port** | `8085` (all interfaces, `0.0.0.0`) |
| **Context Window** | 8192 tokens |
| **GPU Layers** | 99 (full offload to GPU) |
| **Systemd Unit** | `raphael-router.service` |
| **User** | `maynard` |
| **Binary Path** | `/opt/llama.cpp/build/bin/llama-server` |
| **Model Path** | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

---

## 2. What Each Component Does in Plain English

### The Router LLM (Qwen2.5-3B)

A 3-billion-parameter instruction-tuned language model, quantized to 4-bit (Q4_K_M) to fit comfortably in the Orin Nano's memory budget while still delivering useful reasoning. It answers: *"What should we do with this request?"* — routing tasks to the appropriate downstream service (voice, RAG, or a larger model) without the latency cost of a 32B-parameter model.

### llama-server

The HTTP inference server from llama.cpp. It loads the GGUF model into GPU VRAM (all 99 layers offloaded), exposes an OpenAI-compatible API on port `8085`, and handles token generation with an 8192-token context window. It binds to `0.0.0.0` so any node on the LAN can reach it.

### raphael-router.service

A systemd unit that ensures `llama-server` starts at boot, runs as user `maynard`, and auto-restarts on failure (5-second cooldown). It sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and `/usr/local/cuda/lib64` so the CUDA-accelerated kernels resolve correctly on the Jetson's ARM64 SoC.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The playbook runs in two phases:

1. **Package binaries from `agx-orin`** (`192.168.1.117`) — archives `/opt/llama.cpp/build/bin` into a tarball and fetches it to the Ansible control plane. This avoids recompiling on the Orin Nano.
2. **Deploy to `orin-nano`** — unarchives the precompiled ARM64 SM87 binaries, downloads the Qwen2.5-3B GGUF model from Hugging Face, writes the systemd unit, and enables/starts the service.

### Key Playbook Variables

- `llama_dir`: `/opt/llama.cpp`
- `model_dir`: `/opt/models`
- `router_port`: `8085`
- `hf_model_path`: `/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/main/qwen2.5-3b-instruct-q4_k_m.gguf`

### ExecStart Command

```
/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 \
  --ctx-size 8192 --n-gpu-layers 99
```

### Data Flow

1. An incoming request hits `http://orin-nano:8085/v1/chat/completions` (OpenAI-compatible endpoint).
2. The router model triages the request and returns a classification or short answer.
3. Based on the response, the orchestrator escalates to the appropriate downstream service — e.g., the 32B deep-strategist on `agx-orin` (`192.168.1.117:8080`), the vision-language model on `agx-orin` (`192.168.1.117:8082`), or a sidecar on the Orin Nano itself (STT on `8001`, TTS on `8880`, RAG API on `8002`).

### Related Services on `orin-nano`

The `migrate-tier0-to-orin-nano.yml` playbook deploys additional Tier-0 sidecars alongside the router:

- **STT** (faster-whisper `small.en`) — port `8001`
- **TTS** (Kokoro-82M ONNX) — port `8880`
- **RAG** (Qdrant + API) — ports `6333` / `8002`

These share the Orin Nano's GPU and NVMe storage but run in isolated Python venvs under `/opt/raphael-multimodal/` and `/opt/raphael-rag/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:41 PM EST.*
