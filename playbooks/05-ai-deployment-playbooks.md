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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs on the AGX Orin for image understanding tasks.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" profile—pitch lift, pre-emphasis, multi-tap reverb, and stereo widening—stored in `raphael_dsp.json`. The model and voice bundle are downloaded from the `kokoro-onnx` GitHub releases.

### GPT-SoVITS (orin-nano)
A v2/v3 TTS engine cloned from the RVC-Boss repository and installed into `/opt/gpt-sovits` with a dedicated Python venv. Uses JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) built for aarch64. The `finetune-gpt-sovits.yml` playbook handles fine-tuning on verified Great Sage voice clips, stopping inference services first to free the Orin Nano's unified memory.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** targeting specific hosts. Each playbook is idempotent—directories use `state: directory`, git clones use `update: false`, and pip installs use `creates:` guards to skip redundant work.

### Ports & Network Bindings

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | 8090 |
| llama-server (Qwen2.5-Coder) | z170n | (configured in playbook) | — |
| llama-server (Qwen4-35B) | agx-orin | `0.0.0.0` | 8080 |
| Kokoro TTS | agx-orin | — | 8880 |

Raphael Runner binds to localhost only, meaning it's accessed via SSH tunnel or local reverse proxy. The AGX Orin's llama-server binds to all interfaces for network-wide access.

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | User (`maynard`) | ai-master | `Restart=always`, `RestartSec=3`, linger enabled |
| `llama-server.service` | System | z170n | `After=network-online.target` |
| `llama-server.service` | System | agx-orin | `After=network-online.target jetson-clocks.service`, `Restart=always`, `RestartSec=5` |

The ai-master uses **user-level** systemd with `loginctl enable-linger maynard` so the service starts at boot without requiring a login. The GPU nodes use **system-level** units running as `maynard`.

### Data Flow

1. **User → ai-master**: User hits Raphael Runner's web UI (port 8090) or uses the `lab` CLI alias.
2. **ai-master → inference nodes**: Raphael Runner calls OpenAI-compatible endpoints on z170n or agx-orin for LLM completions.
3. **agx-orin TTS**: Kokoro sidecar on port 8880 handles speech synthesis requests, applying DSP post-processing before returning WAV audio.
4. **orin-nano TTS**: GPT-SoVITS backend handles voice-cloned speech; fine-tuning playbooks stop `raphael-tts` and `gpt-sovits-backend` during training to reclaim memory.

### Key Directories

| Path | Node | Purpose |
|------|------|---------|
| `/home/maynard/lab-runner/` | ai-master | Raphael Runner source + venv |
| `/mnt/raphael-state/` | ai-master | Chat thread persistence |
| `/opt/llama.cpp/` | agx-orin | Built llama.cpp binaries |
| `/opt/models/` | agx-orin, z170n | GGUF model files |
| `/opt/raphael-multimodal/` | agx-orin | Kokoro TTS + multimodal venv |
| `/opt/gpt-sovits/` | orin-nano | GPT-SoVITS repo + venv |
| `/opt/raphael-tts-dataset/` | orin-nano | Training clips for fine-tuning |

### Hardware-Agnostic Design

Per the project's `SKILLS.md`, playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without manual edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:25 UTC.*
