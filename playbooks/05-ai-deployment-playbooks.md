# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, vision-language models, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| **ai-master** | `ai-master.yml` | Raphael Runner (FastAPI web app), Python venv with OpenAI/FastAPI/uvicorn |
| **z170n** | `z170n.yml` | llama-server (GTX 1080 Ti), Qwen2.5-Coder with tool-calling template |
| **agx-orin** | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml`, `deploy-orin-multimodal.yml` | llama-server (Qwen4-35B-A3B), Kokoro-82M TTS, Qwen2.5-VL-7B vision model, raphael-stt |
| **orin-nano** | `deploy-gpt-sovits.yml`, `finetune-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine, raphael-tts, gpt-sovits-backend |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)
The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)
An OpenAI-compatible inference server built from the llama.cpp repository. It serves quantized models with full GPU offload (`-ngl 99`). A custom Jinja chat template (`qwen2.5-coder-tools.jinja`) enables tool-calling for Qwen2.5-Coder, injecting function signatures into the system prompt so the model can invoke tools.

### llama-server on AGX Orin (Qwen4-35B-A3B)
A CUDA-accelerated inference server running a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS. Key flags: 32K context, flash attention (`-fa on`), speculative decoding via draft-MTP (`--spec-type draft-mtp`), and CPU offload for token embeddings (`-ot per_layer_token_embd=CPU`). Listens on `0.0.0.0:8080`.

### Qwen2.5-VL-7B (AGX Orin)
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs with 8K context, quantized KV-cache (`-ctk q8_0`, `-ctv q8_0`), and flash attention. Deployed as the `raphael-stt` systemd service with a 1-hour runtime cap (`RuntimeMaxSec=3600`).

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar on port `8880`. Uses the Kokoro-82M model with a mathematically fitted "Great Sage Crystalline DSP" profile (`raphael_dsp.json`) that applies pitch lift, pre-emphasis, and multi-tap reverb to shape the voice character. Served via a FastAPI app in the multimodal venv.

### GPT-SoVITS (orin-nano)
A full TTS engine cloned from the RVC-Boss repository, running in a dedicated venv with JetPack 6 CUDA 12.6 PyTorch wheels. The `finetune-gpt-sovits.yml` playbook stops inference services to free unified memory for training on verified "Great Sage" voice clips stored at `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It's Deployed & Wired Together

### Deployment Mechanism

All services are deployed via **Ansible playbooks** targeting specific hosts. Each playbook is idempotent—directories use `creates:` guards, git clones use `update: false`, and systemd units are only restarted on change via handlers.

### Ports & Network Bindings

| Service | Host | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | 8090 |
| llama-server (Qwen4) | agx-orin | `0.0.0.0` | 8080 |
| raphael-stt (VL model) | agx-orin | `0.0.0.0` | `{{ vision_port }}` |
| Kokoro TTS | agx-orin | — | 8880 |

### Systemd Units

| Unit | Scope | User | Restart Policy |
|------|-------|------|----------------|
| `raphael.service` | user | maynard | `Restart=always`, `RestartSec=3` |
| `llama-server.service` (z170n) | system | `{{ ai_user }}` | After `network-online.target` |
| `llama-server.service` (agx-orin) | system | maynard | `Restart=always`, `RestartSec=5` |
| `raphael-stt` | system | maynard | `RuntimeMaxSec=3600` |

### Key Data Flows

1. **ai-master** runs the Raphael Runner which calls OpenAI-compatible endpoints on the inference nodes.
2. **z170n** clones llama.cpp, builds it, and serves Qwen2.5-Coder with a tool-calling Jinja template that injects function signatures into prompts.
3. **agx-orin** hosts three services: the large Qwen4 MoE model (32K context, speculative decoding), the vision-language model for image understanding, and the Kokoro TTS sidecar with custom DSP.
4. **orin-nano** runs GPT-SoVITS for voice cloning/TTS. The fine-tuning playbook stops `raphael-tts` and `gpt-sovits-backend` to reclaim memory, then trains on isolated audio clips.

### Dependency Chains

- AGX Orin's llama-server depends on `jetson-clocks.service` (ensures GPU clocks are set before inference starts).
- GPT-SoVITS locks specific JetPack 6 CUDA 12.6 wheels via a sentinel file (`.jp6_cudss0_locked`) to prevent pip from upgrading torch/torchaudio to incompatible versions.
- The ai-master playbook explicitly disables retired services (`hermes-dashboard`, `skillclaw-*`) to prevent port conflicts or resource waste.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:52 UTC.*
