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
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathemat**ically fitted "Great Sage Crystalline DSP"** profile—pitch lift, pre-emphasis, multi-tap reverb, and stereo widening—stored in `raphael_dsp.json`. The model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are downloaded from GitHub releases and cached locally.

### GPT-SoVITS (orin-nano)
A voice-cloning TTS engine deployed from the RVC-Boss repository. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) compiled for aarch64. The playbook installs system audio libraries (ffmpeg, sox), locks cuDSS/cuSPARSELt runtime versions, and verifies CUDA availability at deploy time. A companion `finetune-gpt-sovits.yml` playbook handles fine-tuning on verified Great Sage clips, stopping inference services first to free the Orin Nano's unified memory.

---

## 3. How It Is Deployed & Wired Together

### Deployment Mechanism

All services are deployed via **Ansible playbooks** targeting specific host groups. Each playbook is idempotent—tasks use `creates:` guards, `update: false` on git clones, and conditional file checks to avoid redundant work.

### Port & Service Map

| Service | Node | Bind Address | Port | Systemd Unit | Scope |
|---------|------|-------------|------|-------------|-------|
| Raphael Runner | ai-master | 127.0.0.1 | 8090 | `raphael.service` | User (linger) |
| llama-server (Qwen2.5-Coder) | z170n | 0.0.0.0 | 8080 | `llama-server.service` | System |
| llama-server (Qwen4-35B) | agx-orin | 0.0.0.0 | 8080 | `llama-server.service` | System |
| Kokoro TTS | agx-orin | 0.0.0.0 | 8880 | (FastAPI sidecar) | System |
| GPT-SoVITS | orin-nano | — | — | `raphael-tts`, `gpt-sovits-backend` | System |

### Data Flow

1. **User → ai-master**: The user hits the Raphael Runner web UI on port 8090 (localhost only, fronted by a reverse proxy or SSH tunnel).
2. **ai-master → inference nodes**: The Runner calls OpenAI-compatible endpoints on z170n:8080 or agx-orin:8080 for LLM completions.
3. **ai-master → TTS nodes**: Speech synthesis requests route to agx-orin:8880 (Kokoro) or orin-nano (GPT-SoVITS) depending on voice profile.
4. **State persistence**: Chat threads are written to `/mnt/raphael-state/chat_threads.json` on ai-master; model weights live under `/opt/models/` on inference nodes.

### Systemd & Persistence Details

- **ai-master** uses `loginctl enable-linger maynard` so user-scoped services survive reboots without an active login. The unit file lives at `~/.config/systemd/user/raphael.service` and sets `Restart=always` with a 3-second backoff.
- **z170n** and **agx-orin** deploy system-level units to `/etc/systemd/system/llama-server.service` with `After=network-online.target` and `Restart=always`. The AGX Orin unit additionally orders after `jetson-clocks.service` to ensure GPU frequency scaling is configured before inference starts.
- **orin-nano** runs `raphael-tts` and `gpt-sovits-backend` as system services. The fine-tuning playbook explicitly stops both before training to reclaim unified memory, then they are restarted afterward.

### Key Directory Layout

| Path | Node | Purpose |
|------|------|---------|
| `/home/maynard/lab-runner/` | ai-master | Raphael Runner source + venv |
| `/mnt/raphael-state/` | ai-master | Persistent chat thread storage |
| `/opt/llama.cpp/` | z170n, agx-orin | Compiled llama.cpp binaries |
| `/opt/models/` | z170n, agx-orin | Quantized GGUF model files |
| `/opt/raphael-multimodal/` | agx-orin | Kokoro TTS server + venv |
| `/opt/gpt-sovits/` | orin-nano | GPT-SoVITS repo + venv |
| `/opt/raphael-tts-dataset/` | orin-nano | Training clips for fine-tuning |

### Hardware-Agnostic Design

Per the project's `SKILLS.md`, playbooks use Ansible facts (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without manual edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:49 PM EST.*
