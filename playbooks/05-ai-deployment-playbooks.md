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
- **Chat template:** `qwen2.5-coder-tools.jinja` (tool-calling via Jinja)
- **Alias:** `qwen2.5-coder-14b`
- **Systemd unit:** `llama-server.service`, `Restart=always`, `RestartSec=5`
- The playbook also **disables `snap.ollama.listener`** to prevent VRAM contention.

### llama-server on agx-orin (Qwen4-35B-A3B)

A CUDA-accelerated llama.cpp server running the **Qwen4-35B-A3B-UD-IQ4_XS** model (split GGUF, 2 shards) on the Jetson AGX Orin.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` K/V, flash-attention enabled (`-fa on`)
- **Speculative decoding:** draft-MTP with `--spec-draft-n-max 2`
- **Offload strategy:** `per_layer_token_embd=CPU` (embedding layer on CPU to save VRAM)
- **Load mode:** `mmap` with `--lazy-mode on`
- **Metrics & slots:** enabled for observability
- **Systemd unit:** `llama-server.service`, ordered after `jetson-clocks.service`

### Kokoro-82M TTS (agx-orin)

A lightweight ONNX-based text-to-speech sidecar using the **Kokoro-82M** model with a custom "Great Sage Crystalline DSP" post-processing chain.

- **Port:** `8880`
- **Framework:** FastAPI + `kokoro-onnx` + `soundfile`
- **DSP parameters:** mathematically fitted pitch lift (1.08), pre-emphasis, multi-tap reverb, stereo widening—stored in `raphael_dsp.json`
- **Model files:** `kokoro-v1.0.onnx`, `voices-v1.0.bin` in `/opt/raphael-multimodal/tts/kokoro/`
- **Venv:** shared multimodal venv at `/opt/raphael-multimodal/venv`

### GPT-SoVITS (orin-nano)

A high-quality voice-cloning TTS engine (v2/v3) running on the Orin Nano with JetPack 6 CUDA 12.6.

- **Root:** `/opt/gpt-sovits`
- **Venv:** `/opt/gpt-sovits/venv` (Python 3.10)
- **PyTorch:** 2.8.0 aarch64 wheels from `jp6-cu126` release
- **Dependencies:** `ffmpeg`, `sox`, `libopenblas`, CUDA 12.6 libs, cuDNN 9
- **Lock mechanism:** `.jp6_cudss0_locked` sentinel file prevents re-installation; `LD_LIBRARY_PATH` pinned to cuDSS/cuSPARSELt paths

---

## 3. How It's Wired Together

### Deployment Flow

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—tasks use `creates:` guards, `state: present`, and systemd `daemon_reload` to ensure safe re-runs.

### Port Map

| Node | Service | Port |
|------|---------|------|
| `ai-master` | Raphael Runner | `8090` |
| `z170n` | llama-server | `8080` |
| `agx-orin` | llama-server | `8080` |
| `agx-orin` | Kokoro TTS | `8880` |

### Data Flow

1. **User → ai-master:** Chat requests hit the Raphael Runner on port `8090`.
2. **ai-master → inference nodes:** The runner forwards LLM requests to `z170n:8080` or `agx-orin:8080` depending on model routing.
3. **ai-master → TTS:** Speech synthesis requests route to `agx-orin:8880` (Kokoro) or `orin-nano` (GPT-SoVITS).
4. **Response → User:** Audio/text streams back through the runner.

### Systemd & Persistence

- All inference servers run as **system-level** units (`/etc/systemd/system/`) under user `maynard`.
- Raphael Runner runs as a **user-level** unit with `loginctl enable-linger maynard`.
- Every service uses `Restart=always` with a 5-second backoff for crash resilience.
- The z170n playbook explicitly **stops and disables** `snap.ollama.listener` to free GPU VRAM for llama-server.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:48 AM EST.*
