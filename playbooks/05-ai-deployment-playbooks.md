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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs on port `{{ vision_port }}` with 8192 context, Q8 KV-cache quantization, and a 1-hour runtime cap (`RuntimeMaxSec=3600`).

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech server on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" profile—pitch lift, pre-emphasis, multi-tap delay with specific gains, and stereo widening—written as a JSON config and loaded by a FastAPI sidecar.

### GPT-SoVITS (orin-nano)
A voice-cloning TTS engine deployed from the RVC-Boss repository. Uses JetPack 6 CUDA 12.6 PyTorch wheels compiled for aarch64. The fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free unified memory, then trains on verified "Great Sage" voice clips stored in `/opt/raphael-tts-dataset/`.

---

## 3. How It's Deployed & Wired Together

### Deployment Mechanism

All services are deployed via **Ansible playbooks** targeting specific hosts. The pattern is consistent:

1. **Directory creation** — `ansible.builtin.file` ensures paths exist with correct ownership (`maynard`).
2. **Source retrieval** — Git clones for llama.cpp, GPT-SoVITS; pip installs for Python dependencies.
3. **Systemd unit generation** — `ansible.builtin.copy` writes `.service` files to `/etc/systemd/system/` (system-level) or `~/.config/systemd/user/` (user-level).
4. **Enable & start** — `ansible.builtin.systemd` with `daemon_reload: true`, `enabled: true`, `state: started`.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Raphael Runner | ai-master | 8090 (localhost only) |
| llama-server (Qwen4) | agx-orin | 8080 |
| Qwen2.5-VL-7B | agx-orin | `{{ vision_port }}` |
| Kokoro TTS | agx-orin | 8880 |
| llama-server (z170n) | z170n | (configured in unit) |

### Systemd Architecture

- **System-level units** (`/etc/systemd/system/`): llama-server instances, raphael-stt, Kokoro—these run as `maynard` but are managed by root's systemd.
- **User-level units** (`~/.config/systemd/user/`): Raphael Runner—requires `loginctl enable-linger maynard` to survive reboots without an active session.
- **Retired services** (`hermes-*`, `skillclaw-*`): explicitly disabled and stopped by the ai-master playbook to prevent conflicts.

### Data Flow

```
User → ai-master:8090 (Raphael Runner)
         ↓ (OpenAI-compatible API calls)
    agx-orin:8080 (Qwen4-35B LLM)
    agx-orin:vision_port (Qwen2.5-VL)
    agx-orin:8880 (Kokoro TTS)
    orin-nano (GPT-SoVITS TTS)
    z170n (Qwen2.5-Coder)
```

The Raphael Runner acts as the orchestrator, routing requests to the appropriate inference backend. Environment variables like `THREADS_STORE_PATH` configure state persistence. CUDA library paths are set explicitly in systemd units (`LD_LIBRARY_PATH`) to ensure GPU access on Jetson boards. The `hardware/ai-master.yaml` inventory file (referenced in recent changes) defines the ai-master host and its role in the control plane.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:48 UTC.*
