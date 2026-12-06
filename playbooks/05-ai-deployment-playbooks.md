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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs alongside the Qwen4 LLM on the same AGX Orin node, enabling image understanding capabilities.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech engine running on port `8880`. It uses the `kokoro-onnx` library with a custom "Great Sage Crystalline DSP" post-processing layer—mathematically fitted parameters (pitch lift, pre-emphasis, multi-tap delay with specific gains, stereo widening) written to `raphael_dsp.json`. The server is a FastAPI sidecar deployed at `/opt/raphael-multimodal/tts/server.py`.

### GPT-SoVITS (orin-nano)
A v2/v3 voice-cloning TTS engine deployed from the RVC-Boss repository. It runs in a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) force-locked to prevent pip from pulling incompatible upstream builds. The playbook also installs cuDSS and cuSPARSELt runtime libraries and validates CUDA availability at deploy time.

### Fine-Tuning Pipeline (orin-nano)
The `finetune-gpt-sovits.yml` playbook stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory for training. It uses a dedicated training directory at `/opt/raphael-tts-dataset/train_sage` with isolated audio clips, then restarts services afterward.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** run from the control plane. Each playbook targets a specific host group and uses `become: true` for root-level operations where needed (systemd unit creation, apt packages).

### Systemd Units

| Service | Unit Path | Scope | User | Port |
|---------|-----------|-------|------|------|
| raphael.service | `~maynard/.config/systemd/user/raphael.service` | User (linger) | maynard | 8090 (localhost) |
| llama-server (z170n) | `/etc/systemd/system/llama-server.service` | System | ai_user | — |
| llama-server (agx-orin) | `/etc/systemd/system/llama-server.service` | System | maynard | 8080 |
| Kokoro TTS | Deployed as part of multimodal stack | System | maynard | 8880 |

All system-level units use `Restart=always` with a 3–5 second restart delay. The AGX Orin llama-server depends on `jetson-clocks.service` to ensure GPU clocks are configured before inference starts.

### Data Flow

```
User → ai-master:8090 (Raphael Runner)
         ↓ (OpenAI-compatible API calls)
    z170n (Qwen2.5-Coder, tool-calling)
    agx-orin:8080 (Qwen4-35B-A3B, large context)
    agx-orin:8880 (Kokoro TTS)
    orin-nano (GPT-SoVITS voice cloning)
```

The Raphael Runner on ai-master acts as the gateway, routing requests to the appropriate inference backend. Chat history persists at `/mnt/raphael-state/chat_threads.json`.

### Key Design Patterns

- **Hardware-agnostic playbooks:** Per the project's `SKILLS.md`, playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`) and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.
- **Idempotent model downloads:** The Kokoro playbook checks file existence and minimum size before downloading. The GPT-SoVITS playbook uses `creates:` guards on shell tasks to skip if already done.
- **Dependency locking:** GPT-SoVITS explicitly strips `torch`/`torchaudio` from upstream requirements, installs JetPack 6 wheels, then force-reinstalls them to prevent version drift—a critical pattern for Jetson devices where PyPI wheels are incompatible with the ARM64 CUDA stack.
- **Retired service cleanup:** The ai-master playbook explicitly disables legacy services (`hermes-dashboard`, `skillclaw-proxy`, etc.) to prevent zombie processes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:37 UTC.*
