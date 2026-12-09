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

A systemd unit that keeps `llama-server` alive. It runs as user `maynard`, sets `LD_LIBRARY_PATH` to include the llama.cpp build directory and CUDA libraries, and restarts automatically after 5 seconds on failure.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline

The service is deployed via the Ansible playbook `deploy_tier0_router.yml`, which executes in two phases:

1. **Package binaries from `agx-orin`** — The playbook first archives `/opt/llama.cpp/build/bin` on the AGX Orin (which has the same ARM64 SM87 architecture), fetches the tarball to the control plane, then ships it to `orin-nano`. This avoids recompiling on the Nano.

2. **Deploy on `orin-nano`** — The second play:
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
   - Unarchives the precompiled ARM64 SM87 binaries into the build directory.
   - Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face.
   - Writes the `raphael-router.service` systemd unit to `/etc/systemd/system/`.
   - Enables and starts the service.

### Key ExecStart Command

```
llama-server -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99
```

### Data Flow

- **Input:** HTTP requests (OpenAI-compatible `/v1/chat/completions`) arrive on port `8085` from the orchestrator or other services.
- **Processing:** The model performs fast triage — classifying intent, extracting entities, or generating short responses.
- **Output:** JSON responses are returned to the caller, which may then escalate to the 32B model on `agx-orin` (port `8080`) or specialized sidecars (STT on `8001`, TTS on `8880`, RAG on `8002`) based on the router's classification.

### Environment

| Variable | Value |
|----------|-------|
| `LD_LIBRARY_PATH` | `/opt/llama.cpp/build/bin:/usr/local/cuda/lib64` |
| `WorkingDirectory` | `/opt/llama.cpp/build/bin` |
| `Restart` | `always` (5s delay) |
| `WantedBy` | `multi-user.target` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:55 PM EST.*
