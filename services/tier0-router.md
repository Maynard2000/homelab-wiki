# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Node | IP | Role |
|------|----|------|
| `orin-nano` | `192.168.1.117` | Tier-0 router host |
| `agx-orin` | `192.168.1.117` | Binary source (ARM64 SM87) |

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

A 3-billion-parameter instruction-tuned language model, quantized to 4-bit (Q4_K_M) to fit comfortably in the Orin Nano's memory budget while still delivering useful reasoning. It answers: *"What should we do with this request?"* — routing tasks to the appropriate downstream service (voice, RAG, or a larger model) without the latency cost of a 32B-parameter model.

### llama-server

The HTTP inference server from llama.cpp. It loads the GGUF model into GPU VRAM (all 99 layers offloaded), exposes an OpenAI-compatible API on port `8085`, and handles token generation with an 8192-token context window. The `LD_LIBRARY_PATH` is set to include both the local build directory and `/usr/local/cuda/lib64` so CUDA-accelerated kernels are found at runtime.

### raphael-router.service

A systemd unit that runs `llama-server` as user `maynard`, starts after `network.target`, and auto-restarts on failure with a 5-second backoff. It is enabled at `multi-user.target` so it comes up on every boot.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The playbook runs in two phases:

1. **Package from `agx-orin`** — Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the Ansible control plane.
2. **Deploy to `orin-nano`** — Unarchives the binaries, downloads the Qwen2.5-3B GGUF from Hugging Face, writes the systemd unit, and enables/starts the service.

### Key Configuration Details

- **Directories created:** `/opt/llama.cpp/build` and `/opt/models` (owned by `maynard`, mode `0755`)
- **Model download:** `https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/main/qwen2.5-3b-instruct-q4_k_m.gguf` → `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` (300s timeout)
- **ExecStart command:**
  ```
  /opt/llama.cpp/build/bin/llama-server \
    -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
    --host 0.0.0.0 --port 8085 \
    --ctx-size 8192 --n-gpu-layers 99
  ```
- **Handler:** A `Restart raphael-router` handler triggers `daemon_reload` + `state: restarted` whenever the unit file changes.

### Data Flow

```
Client Request → orin-nano:8085 (llama-server)
                    ↓
              Qwen2.5-3B triage decision
                    ↓
         Route to downstream service:
           • raphael-stt   → :8001
           • raphael-rag   → :8002
           • raphael-mapper→ :8003
           • qdrant        → :6333
```

The router sits alongside other Tier-0 sidecars on `orin-nano` (STT, RAG, mapper) as defined in `profile_infra.yaml`. All services run under user `maynard` and are managed via individual systemd units. The router's role is purely dispatch — it classifies intent and forwards to the correct specialist service on the same node or across the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:56 AM EST.*
