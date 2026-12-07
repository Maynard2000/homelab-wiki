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
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" profile—pitch lift, pre-emphasis, multi-tap delay reverb, and stereo widening—stored in `raphael_dsp.json`. The model and voice bundle are downloaded from the `kokoro-onnx` GitHub releases.

### GPT-SoVITS (orin-nano)
A v2/v3 voice-cloning TTS engine deployed from the `RVC-Boss/GPT-SoVITS` repository. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels. A companion fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free the Orin Nano's unified memory, then trains on verified "Great Sage" audio clips from `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

Every service is deployed via **Ansible playbooks** targeting specific host groups. The playbooks are idempotent—they use `creates:` guards, `update: false` on git clones, and conditional file checks to avoid redundant work on re-runs.

### Ports & Network Bindings

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | `8090` |
| llama-server (Qwen2.5-Coder) | z170n | `0.0.0.0` | `8080` |
| llama-server (Qwen4-35B) | agx-orin | `0.0.0.0` | `8080` |
| Kokoro TTS | agx-orin | `0.0.0.0` | `8880` |
| GPT-SoVITS backend | orin-nano | — | managed by systemd |

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | **user** (`maynard`) | ai-master | `Restart=always`, linger enabled, `XDG_RUNTIME_DIR=/run/user/1000` |
| `llama-server.service` | system | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | system | agx-orin | `After=network-online.target jetson-clocks.service`, runs as `maynard`, `RestartSec=5` |
| `raphael-tts` / `gpt-sovits-backend` | system | orin-nano | Stopped during fine-tuning to free memory |

### Data Flow

1. **User → ai-master**: The user hits the Raphael Runner web UI on port 8090 (or uses the `lab` shell alias). The runner forwards requests to the appropriate inference endpoint.
2. **ai-master → z170n / agx-orin**: The runner calls the OpenAI-compatible `/v1/chat/completions` API on whichever llama-server node is appropriate. Tool-calling requests use the Jinja template on z170n to inject function signatures.
3. **ai-master → agx-orin (TTS)**: Text-to-speech requests route to the Kokoro sidecar on port 8880, which returns WAV audio with DSP post-processing applied.
4. **orin-nano (voice cloning)**: GPT-SoVITS provides an alternative TTS path with custom voice models. The fine-tuning playbook prepares training data and runs the training loop when invoked manually.

### Key Directories

| Path | Node | Purpose |
|------|------|---------|
| `/home/maynard/lab-runner/` | ai-master | Raphael Runner source + venv |
| `/mnt/raphael-state/chat_threads.json` | ai-master | Persistent chat history |
| `/opt/llama.cpp/` | z170n, agx-orin | Compiled llama.cpp binaries |
| `/opt/models/` | z170n, agx-orin | GGUF model files + Jinja templates |
| `/opt/raphael-multimodal/` | agx-orin | Kokoro TTS server + venv |
| `/opt/gpt-sovits/` | orin-nano | GPT-SoVITS repo + venv |
| `/opt/raphael-tts-dataset/` | orin-nano | Training audio clips for fine-tuning |

### Hardware-Agnostic Design

Per the project's `SKILLS.md`, playbooks use Ansible `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without manual edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:23 AM EST.*
