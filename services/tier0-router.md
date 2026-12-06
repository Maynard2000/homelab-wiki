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

Rather than compiling llama.cpp on the Orin Nano (slow, error-prone), the playbook builds binaries on the more powerful **AGX Orin**, archives them into `/tmp/llama-bin-orin.tar.gz`, fetches the archive to the Ansible control plane, then pushes and unpacks it on the Orin Nano. This guarantees the ARM64 SM87 instruction set is correctly targeted without requiring a native build on the constrained device.

### Co-located Tier-0 Sidecars

The same Orin Nano also hosts three companion services deployed by `migrate-tier0-to-orin-nano.yml`:

| Service | Port | Purpose |
|---------|------|---------|
| `raphael-stt` | 8001 | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | 8880 | Text-to-speech (Kokoro-82M ONNX) |
| `raphael-rag` | 8002 | Retrieval-augmented generation (Qdrant on port 6333) |

These were migrated off the AGX Orin and decommissioned there after health verification on the Orin Nano.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow (Ansible Playbook: `deploy_tier0_router.yml`)

```
┌─────────────┐   archive    ┌──────────────┐   fetch     ┌───────────────┐
│  agx-orin   │ ──────────► │ /tmp/llama-  │ ──────────► │ Control Plane │
│ build/bin   │  tar.gz     │ bin-orin.tar │  flat copy  │ /tmp/llama-   │
└─────────────┘             └──────────────┘             │ bin-orin.tar  │
                                                         └───────┬───────┘
                                                                 │ unarchive
                                                                 ▼
                                                         ┌───────────────┐
                                                         │   orin-nano   │
                                                         │ /opt/llama.cpp│
                                                         │   /build/bin  │
                                                         └───────────────┘
```

**Step-by-step:**

1. **Archive on AGX Orin** — `ansible.builtin.archive` compresses `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`.
2. **Fetch to control plane** — `ansible.builtin.fetch` pulls the archive locally.
3. **Create directories on Orin Nano** — `/opt/llama.cpp/build` and `/opt/models` (owned by `maynard`, mode `0755`).
4. **Unarchive binaries** — `ansible.builtin.unarchive` extracts to `/opt/llama.cpp/build/`.
5. **Download model** — `ansible.builtin.get_url` pulls `qwen2.5-3b-instruct-q4_k_m.gguf` from Hugging Face to `/opt/models/` (300 s timeout).
6. **Install systemd unit** — Writes `/etc/systemd/system/raphael-router.service` with the full `ExecStart` command.
7. **Enable and start** — `daemon_reload: true`, `enabled: true`, `state: started`. A handler restarts the service if the unit file changes.

### Systemd Unit Breakdown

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

Key flags: `--n-gpu-layers 99` forces all layers onto the Jetson GPU; `--ctx-size 8192` sets the context window; `Restart=always` with a 5-second delay ensures resilience.

### Data Flow at Runtime

```
Client Request ──► :8085 (llama-server / Qwen2.5-3B)
                         │
                         ▼  (triage decision)
              ┌──────────┼──────────┐
              ▼          ▼          ▼
         :8001 STT   :8880 TTS   :8002 RAG
         (Whisper)   (Kokoro)   (Qdrant :6333)
```

All four services bind to `0.0.0.0` on the Orin Nano, making them reachable across the Tailscale mesh. The router at port 8085 is the entry point; downstream sidecars are called by the router's orchestration logic.

### Health Verification

The migration playbook confirms each sidecar is alive by hitting `http://localhost:<port>/health` with up to 10 retries at 2-second intervals. The router itself is verified implicitly by the systemd `state: started` succeeding.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:09 UTC.*
