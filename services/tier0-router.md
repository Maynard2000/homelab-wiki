# Tier-0 Router Service

## Overview

The Tier-0 Router is the fast-triage LLM service running on the **Orin Nano** node. It provides low-latency, lightweight language-model inference using a quantized Qwen2.5-3B model served via `llama-server` from the llama.cpp project. Its role in the homelab architecture is to act as a quick-response "router" — the first brain that triages incoming requests before they are escalated to larger models or specialized sidecars.

---

## 1. What Is Installed and Configured

| Component | Detail |
|-----------|--------|
| **Host** | `orin-nano` (ARM64, NVIDIA Jetson Orin Nano) |
| **Model** | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Model Source** | Hugging Face (`Qwen/Qwen2.5-3B-Instruct-GGUF`) |
| **Inference Engine** | `llama-server` (precompiled ARM64 SM87 binaries) |
| **Binary Origin** | Built on `agx-orin`, archived, fetched to control plane, then deployed |
| **Listen Port** | `8085` (all interfaces, `0.0.0.0`) |
| **Context Window** | 8192 tokens |
| **GPU Layers** | 99 (full offload to GPU) |
| **Systemd Unit** | `raphael-router.service` |
| **User** | `maynard` |
| **Binary Path** | `/opt/llama.cpp/build/bin/llama-server` |
| **Model Path** | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| **Library Path** | `LD_LIBRARY_PATH` includes `/opt/llama.cpp/build/bin` and `/usr/local/cuda/lib64` |

---

## 2. What Each Component Does in Plain English

### The Router LLM (Qwen2.5-3B)

This is a 3-billion-parameter instruction-tuned language model, quantized to 4-bit (Q4_K_M) to fit comfortably in the Orin Nano's memory budget while still delivering useful reasoning. It answers the question: *"What should we do with this request?"* — routing tasks to the appropriate downstream service (voice, RAG, or a larger model) without the latency cost of a heavyweight model.

### llama-server

The HTTP inference server from the llama.cpp project. It loads the GGUF model file, exposes an OpenAI-compatible API on port 8085, and handles token generation with full GPU acceleration (`--n-gpu-layers 99`). It restarts automatically on failure with a 5-second backoff.

### Precompiled Binary Pipeline

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted and avoids redundant compilation.

---

## 3. How It Is Deployed and Wired Together

### Deployment Playbook: `deploy_tier0_router.yml`

The playbook runs in two phases across two hosts:

**Phase 1 — Package on `agx-orin`:**

1. Archive `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz` (gzip format).
2. Fetch the archive to the Ansible control plane at `/tmp/llama-bin-orin.tar.gz`.

**Phase 2 — Deploy on `orin-nano` (with `become: true`):**

1. **Create directories** — `/opt/llama.cpp/build` and `/opt/models`, owned by `maynard`, mode `0755`.
2. **Unarchive binaries** — Extract the tarball into `/opt/llama.cpp/build/`.
3. **Download model** — Pull `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face (`https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/main/qwen2.5-3b-instruct-q4_k_m.gguf`) to `/opt/models/`, with a 300-second timeout.
4. **Install systemd unit** — Write `/etc/systemd/system/raphael-router.service` and notify the restart handler.
5. **Enable and start** — `daemon_reload: true`, `enabled: true`, `state: started`.

### Systemd Unit Detail

```ini
[Unit]
Description=Raphael Tier-0 Fast Triage Router (Qwen2.5-3B)
After=network.target

[Service]
Type=simple
User=maynard
WorkingDirectory=/opt/llama.cpp/build/bin
Environment="LD_LIBRARY_PATH=/opt/llama.cpp/build/bin:/usr/local/cuda/lib64"
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 --port 8085 \
  --ctx-size 8192 --n-gpu-layers 99
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key flags: `--host 0.0.0.0` binds all interfaces; `--n-gpu-layers 99` offloads every layer to the Jetson GPU; `--ctx-size 8192` sets the context window.

### Relationship to Other Tier-0 Services

The Orin Nano also hosts three sibling sidecars deployed by `migrate-tier0-to-orin-nano.yml`:

| Service | Port | Role |
|---------|------|------|
| `raphael-router` | 8085 | Fast triage LLM (this page) |
| `raphael-stt` | 8001 | Speech-to-text (faster-whisper `small.en`) |
| `raphael-tts` | 8880 | Text-to-speech (Kokoro-82M ONNX) |
| `raphael-rag` | 8002 | Retrieval-augmented generation (Qdrant on port 6333) |

All four services run under the `maynard` user, share the Orin Nano's GPU, and are managed as independent systemd units. The router at port 8085 is the entry point — it receives requests, decides which sidecar or external model should handle them, and dispatches accordingly. The sidecars were migrated off the AGX Orin (the playbook explicitly stops and disables them there) to consolidate the Tier-0 workload on the smaller, always-on Jetson.

### Data Flow Summary

```
Client Request
      │
      ▼
raphael-router :8085  (Qwen2.5-3B triage)
      │
      ├──▶ raphael-stt :8001   (audio → text)
      ├──▶ raphael-tts :8880   (text → audio)
      ├──▶ raphael-rag :8002   (knowledge retrieval)
      └──▶ External/larger model (escalation)
```

The router is stateless per-request, restarts on crash within 5 seconds, and serves an OpenAI-compatible chat completions endpoint — making it a drop-in replacement for any client expecting a standard `/v1/chat/completions` API.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:16 AM EST.*
