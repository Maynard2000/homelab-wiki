# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Node | Role |
|------|------|
| `orin-nano` (`192.168.1.117`) | Tier-0 router host |
| `agx-orin` (`192.168.1.117`) | Binary source (ARM64 SM87) |

> **Note:** Both hostnames resolve to the same IP in the current inventory. The `agx-orin` serves as the build machine whose precompiled ARM64 SM87 `llama-server` binaries are packaged and shipped to `orin-nano` for deployment.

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

The HTTP inference server from llama.cpp. It loads the GGUF model into GPU memory (all 99 layers offloaded), exposes an OpenAI-compatible API on port `8085`, and handles token generation with an 8192-token context window.

### raphael-router.service

A systemd unit that ensures `llama-server` starts on boot, runs as user `maynard`, and auto-restarts after 5 seconds if it crashes. It sets `LD_LIBRARY_PATH` to include both the llama.cpp build directory and CUDA libraries for GPU access.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The Ansible playbook executes in two phases:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the Ansible control plane

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`)
- Unarchives the precompiled ARM64 SM87 binaries into the build directory
- Downloads the Qwen2.5-3B Q4_K_M GGUF model from Hugging Face (300s timeout)
- Writes the `raphael-router.service` systemd unit file
- Enables and starts the service

### Service Configuration

The systemd unit launches:

```
llama-server -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99
```

| Setting | Value |
|---------|-------|
| Bind address | `0.0.0.0:8085` |
| Context size | 8192 tokens |
| GPU layers | 99 (full offload) |
| Restart policy | Always, 5s delay |
| Environment | `LD_LIBRARY_PATH` includes CUDA |

### Data Flow

1. Incoming requests hit `orin-nano:8085` via the OpenAI-compatible API
2. `llama-server` performs inference using the Qwen2.5-3B model fully on GPU
3. Response is returned to the caller (typically the orchestrator or task engine)
4. If the task requires deeper reasoning, the router's output triggers escalation to larger models or specialized sidecars

### Co-located Tier-0 Sidecars

Per `migrate-tier0-to-orin-nano.yml`, the Orin Nano also hosts additional Tier-0 services:

- **STT (Speech-to-Text):** Port `8001` — faster-whisper `small.en` model
- **TTS (Text-to-Speech):** Port `8880` — Kokoro-82M ONNX with custom DSP
- **RAG API:** Port `8002` — retrieval-augmented generation endpoint
- **Qdrant:** Port `6333` — vector database for embeddings

These share the same node but run in isolated Python venvs under `/opt/raphael-multimodal` and `/opt/raphael-rag`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:25 PM EST.*
