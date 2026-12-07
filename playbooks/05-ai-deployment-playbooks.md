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

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathemat**ically fitted DSP profile** (`raphael_dsp.json`) with pitch lift, pre-emphasis, and multi-tap reverb to produce the "Great Sage Crystalline" voice. The server lazily loads the Kokoro model on first request and caches it in memory.

### GPT-SoVITS (orin-nano)
A v2/v3 voice-cloning TTS engine deployed from the RVC-Boss repository. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels. The `finetune-gpt-sovits.yml` playbook handles training on verified Great Sage clips, stopping inference services first to free the Orin Nano's unified memory.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

All services are deployed via Ansible playbooks targeting specific hosts. The playbooks follow a consistent pattern:

1. **Directory setup** — Create model/service directories with correct ownership (`maynard:maynard`).
2. **Dependency installation** — System packages via `apt`, Python deps via `pip` into isolated venvs.
3. **Service unit creation** — Write systemd unit files (system-level for GPU services, user-level for Raphael Runner).
4. **Enable & start** — `systemctl enable --now` with `daemon_reload`.

### Port Map

| Service | Host | Port | Bind Address |
|---------|------|------|--------------|
| Raphael Runner | ai-master | 8090 | 127.0.0.1 (localhost only) |
| llama-server (Qwen2.5-Coder) | z170n | 8080 | 0.0.0.0 |
| llama-server (Qwen4-35B) | agx-orin | 8080 | 0.0.0.0 |
| Kokoro TTS | agx-orin | 8880 | 0.0.0.0 |
| GPT-SoVITS backend | orin-nano | varies | 0.0.0.0 |

### Systemd Units

| Unit | Scope | Host | Key Details |
|------|-------|------|-------------|
| `raphael.service` | user | ai-master | `Restart=always`, `RestartSec=3`, linger enabled |
| `llama-server.service` | system | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | system | agx-orin | `After=jetson-clocks.service`, `RestartSec=5` |
| `raphael-tts` | system | orin-nano | Stopped during fine-tuning to free memory |
| `gpt-sovits-backend` | system | orin-nano | Stopped during fine-tuning |

### Data Flows

- **Raphael Runner → llama-server**: The runner on ai-master calls OpenAI-compatible endpoints on z170n or agx-orin for LLM inference.
- **Kokoro TTS ← text input**: Accepts text via HTTP POST, returns WAV audio with DSP applied.
- **GPT-SoVITS training pipeline**: `finetune-gpt-sovits.yml` stops inference services, runs training on clips in `/opt/raphael-tts-dataset/train_sage`, then services are restarted.

### Hardware-Agnostic Design

Per the project's `SKILLS.md`, playbooks use Ansible `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:44 AM EST.*
