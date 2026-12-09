# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, vision-language models, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI), Python venv |
| `z170n` | `z170n.yml` | llama-server (GTX 1080 Ti) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)

The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** quantized model with full GPU offload (`--n-gpu-layers 99`) on the GTX 1080 Ti.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 24 576 tokens
- **KV-cache:** `q8_0` quantized for both K and V
- **Chat template:** `qwen2.5-coder-tools.jinja` (Jinja-enabled via `--jinja`)
- **Parallelism:** 1 slot (`--parallel 1`)
- **Alias:** `qwen2.5-coder-14b`
- **Systemd unit:** `llama-server.service` (system-level, `Restart=always`, `RestartSec=5`)
- **GPU conflict guard:** `snap.ollama.listener` is explicitly stopped and disabled to prevent VRAM contention

### llama-server on agx-orin (Qwen4-35B-A3B)

A CUDA-accelerated llama.cpp inference server running the **Qwen4-35B-A3B** model (UD-IQ4_XS quantized, 2-shard GGUF) on the Jetson AGX Orin.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` for both K and V
- **Flash attention:** enabled (`-fa on`)
- **Load mode:** `mmap` with lazy loading (`--lazy-mode on`)
- **Offload:** `-ngl 99` (full GPU), with token embeddings pinned to CPU (`-ot per_layer_token_embd=CPU`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp`, `--spec-draft-n-max 2`)
- **Parallelism:** 1 slot with `--slots` and `--metrics` enabled
- **Systemd unit:** `llama-server.service` (system-level, ordered after `jetson-clocks.service`)

### Kokoro-82M TTS Sidecar (agx-orin)

A lightweight text-to-speech service using the **Kokoro-82M ONNX** model with a custom "Great Sage Crystalline DSP" post-processing layer. Deployed as a FastAPI sidecar within the `/opt/raphael-multimodal` venv.

- **Port:** `8880`
- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` in `/opt/raphael-multimodal/tts/kokoro/`
- **DSP parameters:** `raphael_dsp.json` with pitch lift (1.08), pre-emphasis (0.085), 3-tap reverb, stereo widening (6.8 ms), and MSE loss (0.201)
- **Dependencies:** `kokoro-onnx`, `soundfile` installed into the multimodal venv

### GPT-SoVITS TTS Engine (orin-nano)

A full GPT-SoVITS v2/v3 voice-cloning TTS engine deployed on the Orin Nano edge device.

- **Root:** `/opt/gpt-sovits`
- **Venv:** `/opt/gpt-sovits/venv` (Python 3.10)
- **PyTorch:** JetPack 6 CUDA 12.6 wheels (`torch 2.8.0`, `torchaudio 2.8.0` for aarch64)
- **System deps:** ffmpeg, sox, libopenblas, CUDA 12.6 libraries, cuDNN 9
- **Lock file:** `.jp6_cudss0_locked` ensures cuDSS/cuSPARSELt runtime libs stay pinned

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—verified with `--check --diff` before apply—and uses `become: true` for system-level tasks.

### Service Wiring

| Service | Host | Port | Systemd Unit |
|---------|------|------|--------------|
| Raphael Runner | `ai-master` | `8090` (localhost) | User-level (linger) |
| llama-server | `z170n` | `8080` | `llama-server.service` |
| llama-server | `agx-orin` | `8080` | `llama-server.service` |
| Kokoro TTS | `agx-orin` | `8880` | FastAPI sidecar |
| GPT-SoVITS | `orin-nano` | — | `/opt/gpt-sovits` |

### Data Flow

1. **User → Raphael Runner** (`ai-master:8090`): Chat requests enter via the FastAPI gateway.
2. **Raphael → Inference nodes**: The runner routes LLM requests to `z170n:8080` or `agx-orin:8080` depending on model selection.
3. **Raphael → TTS nodes**: Speech synthesis requests are dispatched to `agx-orin:8880` (Kokoro) or `orin-nano` (GPT-SoVITS) based on voice profile.
4. **Thread persistence**: Chat history is written to `/mnt/raphael-state/chat_threads.json` on ai-master.

### Key Directories

- **z170n:** `/home/maynard/ai-stack/` (llama.cpp build, models, GGUF files)
- **agx-orin:** `/opt/llama.cpp/` (CUDA build), `/opt/models/` (Qwen4 GGUF shards), `/opt/raphael-multimodal/` (Kokoro TTS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:55 AM EST.*
