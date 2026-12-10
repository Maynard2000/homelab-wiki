# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks in `~/homelab-iac`. Each node runs specialized inference workloads—LLM serving, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture follows a **right-sized inference** philosophy: everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). All inference runs 100% locally on the LAN and over Tailscale HTTPS.

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI) |
| `z170n` | `z170n.yml` | llama-server (GTX 1080 Ti) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (`ai-master`)

The central web interface and AI gateway. A FastAPI app served by uvicorn on `127.0.0.1:8090` that handles routing, tool registries, and state management—never heavy model weights or vector databases. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on `z170n` (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** quantized model with full GPU offload on the GTX 1080 Ti.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 24 576 tokens
- **KV-cache:** `q8_0` quantized for both K and V
- **GPU layers:** 99 (full offload)
- **CUDA arch:** `61` (Pascal)
- **Model path:** `/home/maynard/ai-stack/models/Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf`

### llama-server on `agx-orin` (Jetson AGX Orin)

A CUDA-accelerated inference server running the **Qwen4-35B-A3B-UD-IQ4_XS** model for deep reasoning and complex code surgery.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` for K and V, flash attention enabled
- **GPU layers:** 99 (full offload)
- **Speculative decoding:** `draft-mtp` with 2 draft tokens
- **Offload:** `per_layer_token_embd` to CPU
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Systemd unit:** `/etc/systemd/system/llama-server.service` (restarts on failure after 5s)

### Kokoro-82M TTS on `agx-orin`

A FastAPI sidecar serving the **Kokoro-82M ONNX** model with a mathematically fitted "Great Sage Crystalline DSP" post-processing chain.

- **Port:** `8880`
- **Model:** `kokoro-v1.0.onnx` + `voices-v1.0.bin`
- **DSP parameters:** pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb, stereo widening 6.8 ms
- **Venv:** `/opt/raphael-multimodal/venv`
- **Server script:** `/opt/raphael-multimodal/tts/server.py`

### GPT-SoVITS on `orin-nano`

A v2/v3 TTS engine cloned from the RVC-Boss repository, running on JetPack 6 with CUDA 12.6 PyTorch wheels.

- **Root:** `/opt/gpt-sovits`
- **Venv:** `/opt/gpt-sovits/venv` (Python 3.10, torch 2.8.0 aarch64)
- **Adapter dir:** `/opt/raphael-multimodal/tts`
- **CUDA libs:** cuDNN 9, cuDSS < 0.6, cuSPARSELt force-locked
- **Audio deps:** ffmpeg, sox, libsox-fmt-all

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. Playbooks are inspected and committed to Git before execution. Each playbook:

1. Installs system dependencies via `apt`
2. Creates directory structures owned by `maynard`
3. Downloads/clones model weights and source code
4. Writes systemd unit files to `/etc/systemd/system/`
5. Enables and starts services with `daemon_reload`

### Service Topology & Ports

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Raphael Runner | `ai-master` | 8090 | HTTP (localhost) |
| llama-server (14B) | `z170n` | 8080 | HTTP (OpenAI-compat) |
| llama-server (35B) | `agx-orin` | 8080 | HTTP (OpenAI-compat) |
| Kokoro TTS | `agx-orin` | 8880 | HTTP (FastAPI) |

### Data Flow

- **ai-master** routes requests to the appropriate inference node based on task complexity
- **z170n** handles fast, everyday queries and tool loops (high token rate on discrete VRAM)
- **agx-orin** escalates complex planning and multi-file code surgery to the 32B model
- **TTS services** (Kokoro on agx-orin, GPT-SoVITS on orin-nano) provide voice synthesis
- All traffic stays local on the LAN or over Tailscale HTTPS—no cloud dependencies

### Systemd & Persistence

Every inference service runs as a **system-level** systemd unit under user `maynard`, with `Restart=always` and `RestartSec=5`. The Raphael Runner on ai-master uses a **user-level** unit with `loginctl enable-linger maynard` to survive reboots without an active login session.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:16 AM EST.*
