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
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" profile—pitch lift, pre-emphasis, multi-tap delay reverb, and stereo widening—stored in `raphael_dsp.json`. Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are downloaded from GitHub releases.

### GPT-SoVITS (orin-nano)
A v2/v3 voice-cloning TTS engine deployed from the RVC-Boss repository. It runs in a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels. The fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free the Orin Nano's unified memory, then trains on verified "Great Sage" voice clips from `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Mechanism

All services are deployed via **Ansible playbooks** targeting specific host groups. Each playbook is idempotent—directories use `state: directory`, git clones use `update: false`, and pip installs use `creates:` guards.

### Ports & Network Bindings

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | 8090 |
| llama-server (Qwen4) | agx-orin | `0.0.0.0` | 8080 |
| Kokoro TTS | agx-orin | `0.0.0.0` | 8880 |
| llama-server (Qwen2.5-Coder) | z170n | (default) | (default) |

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | User (`maynard`) | ai-master | `Restart=always`, `RestartSec=3`, linger enabled |
| `llama-server.service` | System | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | System | agx-orin | `After=network-online.target jetson-clocks.service`, `RestartSec=5`, runs as `maynard` |

On ai-master, the playbook also explicitly **disables retired services** (`hermes-dashboard`, `hermes-gateway`, `skillclaw-dashboard`, `skillclaw-evolve`, `skillclaw-proxy`) to prevent conflicts.

### Data Flow

1. **User → ai-master**: The user hits the Raphael Runner web UI (or uses `lab` alias) on port 8090.
2. **ai-master → inference nodes**: The Runner forwards OpenAI-compatible API requests to the appropriate llama-server endpoint (z170n or agx-orin:8080).
3. **agx-orin TTS**: Kokoro sidecar on port 8880 handles speech synthesis requests, applying DSP post-processing before returning WAV audio.
4. **orin-nano TTS**: GPT-SoVITS backend handles voice-cloned speech; fine-tuning is a separate offline operation that temporarily stops inference services.

### Key Design Decisions

- **Hardware-agnostic playbooks**: Per `SKILLS.md`, playbooks use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades without edits.
- **Token-efficient investigation**: The team uses `grep_repo` first to extract matching lines across playbooks rather than reading entire files sequentially, respecting context budget telemetry.
- **Memory management on Orin Nano**: The fine-tuning playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` before training, then restarts them afterward—critical on a device with unified memory shared between CPU and GPU.
- **JetPack 6 wheel pinning**: GPT-SoVITS deployment force-locks specific PyTorch/Torchaudio wheels built for JetPack 6 CUDA 12.6, filtering them out of the upstream `requirements.txt` to prevent pip from pulling incompatible x86 builds.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:40 UTC.*
