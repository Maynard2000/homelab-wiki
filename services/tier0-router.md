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

The inference engine from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API (`/v1/chat/completions`, `/health`), and handles tokenization, KV-cache management, and GPU offloading. The `--n-gpu-layers 99` flag ensures all layers run on the Orin Nano's integrated GPU rather than falling back to CPU.

### The Tiering Logic (lab-runner)

The `lab-runner` web application classifies incoming prompts into tiers (`CHAT`, `CODE`, `STRATEGY`) and selects the appropriate backend:

- **CHAT** → tries the Tier-0 Router at `http://192.168.1.116:8085/v1` (Qwen2.5-3B)
- **CODE** → falls back to `z170n` running Qwen2.5-Coder-7B
- **STRATEGY** → routes to the main model at `http://{orin_host}:8080/v1`

A health check (`/health` endpoint, 0.5 s timeout) gates each fallback — if the preferred backend is unreachable, the request is escalated.

### Co-located Sidecars (Same Node)

The Orin Nano also hosts STT, TTS, and RAG sidecars deployed by `migrate-tier0-to-orin-nano.yml`:

| Service | Port |
|---------|------|
| STT (faster-whisper) | `8001` |
| TTS (Kokoro-82M) | `8880` |
| Qdrant (vector DB) | `6333` |
| RAG API | `8002` |

These share the node's NVMe storage and GPU but run in isolated Python venvs under `/opt/raphael-multimodal` and `/opt/raphael-rag`.

---

## 3. How It Is Deployed and Wired Together

### Deployment Pipeline (deploy_tier0_router.yml)

The Ansible playbook executes in two phases:

1. **Package phase** (on `agx-orin`): Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane.
2. **Deploy phase** (on `orin-nano`):
   - Creates `/opt/llama.cpp/build` and `/opt/models` directories (owner: `maynard`).
   - Unarchives the precompiled ARM64 SM87 binaries.
   - Downloads the Qwen2.5-3B Q4_K_M GGUF from Hugging Face (300 s timeout).
   - Writes the `raphael-router.service` systemd unit.
   - Enables and starts the service; a handler restarts it on config change.

### Systemd Unit Details

```ini
[Service]
Type=simple
User=maynard
WorkingDirectory=/opt/llama.cpp/build/bin
Environment="LD_LIBRARY_PATH=/opt/llama.cpp/build/bin:/usr/local/cuda/lib64"
ExecStart=.../llama-server -m .../Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99
Restart=always
RestartSec=5
```

Key points:
- `LD_LIBRARY_PATH` includes CUDA libs so the binary finds GPU runtime libraries.
- `Restart=always` with a 5-second delay ensures the router self-heals after crashes.
- `After=network.target` guarantees network availability before inference starts.

### Data Flow

```
User Request
    │
    ▼
lab-runner (classify_tier)
    │
    ├─ CHAT ──► orin-nano:8085 (Tier-0 Router, Qwen2.5-3B)
    │               │ (health fail?)
    │               ▼
    ├─ CODE ──► z170n (Qwen2.5-Coder-7B)
    │
    └─ STRATEGY ──► orin-nano:8080 (main model)
```

The Tier-0 Router is the **first stop** for conversational queries. If it responds within the health-check window, the answer is returned directly — saving GPU cycles on the heavier nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **GGUF** | GPT-Generated Unified Format | The model file format used by llama.cpp; stores weights + metadata in a single file optimized for CPU/GPU inference. |
| **KV-cache** | Key-Value Cache | GPU memory buffer storing attention keys/values for the context window; `--ctx-size 8192` controls its size. |
| **LLM** | Large Language Model | The category of model powering the router; 3B parameters is small enough for edge devices. |
| **SM87** | Streaming Multiprocessor Architecture 8.7 | NVIDIA GPU compute capability for the Orin Nano's Ampere-based GPU; binaries must be compiled for this target. |
| **NVMe** | Non-Volatile Memory Express | High-speed storage on the Orin Nano where models and sidecar data live. |
| **API** | Application Programming Interface | The OpenAI-compatible HTTP interface `llama-server` exposes for chat

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:59 AM EST.*
