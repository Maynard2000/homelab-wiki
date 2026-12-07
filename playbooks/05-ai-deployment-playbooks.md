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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs on the AGX Orin's CUDA stack for image+text understanding tasks.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar served by a FastAPI app on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" profile—pitch lift, pre-emphasis, and multi-tap reverb—stored in `raphael_dsp.json`. The model and voice bundle are downloaded from the `kokoro-onnx` GitHub releases.

### GPT-SoVITS (orin-nano)
A v2/v3 TTS engine cloned from `RVC-Boss/GPT-SoVITS`, installed in a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels. The fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free the Orin Nano's unified memory, then trains on verified "Great Sage" voice clips stored at `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Ports & Network Bindings

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | `8090` |
| llama-server (Qwen2.5-Coder) | z170n | `0.0.0.0` | `8080` |
| llama-server (Qwen4-35B) | agx-orin | `0.0.0.0` | `8080` |
| Kokoro TTS | agx-orin | `0.0.0.0` | `8880` |

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | User (`maynard`) | ai-master | `Restart=always`, `RestartSec=3`, linger enabled |
| `llama-server.service` | System | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | System | agx-orin | `After=network-online.target jetson-clocks.service`, runs as `maynard` |
| `raphael-tts` / `gpt-sovits-backend` | System | orin-nano | Stopped during fine-tuning to free memory |

### Deployment Flow

1. **Ansible playbooks** target each host by inventory name (`ai-master`, `z170n`, `agx-orin`, `orin-nano`).
2. **Directory scaffolding** — playbooks create model directories (`/opt/models`, `/opt/raphael-multimodal`), venvs, and tool folders owned by the service user.
3. **Source retrieval** — `ansible.builtin.git` clones repos (llama.cpp, GPT-SoVITS) with `update: false` to avoid overwriting local changes.
4. **Dependency installation** — `ansible.builtin.pip` installs Python packages into per-service venvs; on Jetson nodes, pre-built CUDA 12.6 aarch64 wheels are force-locked to prevent pip from pulling incompatible x86 torch builds.
5. **Config & templates** — `ansible.builtin.copy` writes systemd unit files, Jinja chat templates, and DSP parameter JSONs inline.
6. **Service activation** — `ansible.builtin.systemd` enables and starts each unit; handlers trigger restarts on config changes.
7. **Cleanup** — retired services (`hermes-dashboard`, `skillclaw-proxy`, etc.) are explicitly disabled and stopped on ai-master.

### Data Flow

The Raphael Runner on ai-master acts as the orchestrator: it calls OpenAI-compatible endpoints on z170n and agx-orin for LLM inference, and hits the Kokoro/GPT-SoVITS TTS endpoints for speech output. Chat history persists to a shared JSON file. The fine-tuning pipeline on orin-nano produces updated voice models that feed back into the TTS services, completing a closed loop from prompt to voice.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:00 PM EST.*
