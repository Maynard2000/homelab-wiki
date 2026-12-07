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
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathemat**ically fitted "Great Sage Crystalline DSP"** profile—pitch lift, pre-emphasis, multi-tap delay reverb, and stereo widening—loaded from `raphael_dsp.json`. The model and voice bundle are downloaded from the `kokoro-onnx` GitHub releases.

### GPT-SoVITS (orin-nano)
A full TTS engine cloned from the `RVC-Boss/GPT-SoVITS` repository. Deployed into `/opt/gpt-sovits` with a dedicated Python venv using JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0 for aarch64). The playbook force-locks compatible `nvidia-cudss` and `cusparselt` runtime libraries and verifies CUDA availability at deploy time. A companion `finetune-gpt-sovits.yml` playbook stops inference services to free the Orin Nano's unified memory, then trains on verified clips in `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Port Map

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | `8090` |
| llama-server (Qwen2.5-Coder) | z170n | `0.0.0.0` | (default 8080) |
| llama-server (Qwen4-35B) | agx-orin | `0.0.0.0` | `8080` |
| Kokoro TTS | agx-orin | `0.0.0.0` | `8880` |

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | **User** (`maynard`) | ai-master | `Restart=always`, `RestartSec=3`, linger enabled, `WantedBy=default.target` |
| `llama-server.service` | System | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | System | agx-orin | `After=network-online.target jetson-clocks.service`, runs as `maynard`, `RestartSec=5` |
| `raphael-tts` / `gpt-sovits-backend` | System | orin-nano | Stopped during fine-tuning to free memory |

### Deployment Flow

1. **Ansible playbooks** target each host by inventory name (`ai-master`, `z170n`, `agx-orin`, `orin-nano`) with `become: true` for root privileges.
2. **Directory scaffolding** — playbooks create owned directories (`/opt/models`, `/opt/llama.cpp`, `/opt/raphael-multimodal`, `/home/maynard/lab-runner`) with `mode: "0775"` or `"0755"`.
3. **Source acquisition** — git clones (llama.cpp, GPT-SoVITS) use `update: false` for idempotency; model files are downloaded with size-check guards.
4. **Python environments** — each node gets an isolated venv. Dependencies are installed via `ansible.builtin.pip` or shell tasks. Jetson nodes use pre-built aarch64 wheels from `jetson-wheels` releases to match JetPack 6 / CUDA 12.6.
5. **Service unit files** are written with `ansible.builtin.copy`, then enabled and started via `ansible.builtin.systemd` with `daemon_reload: true`.
6. **Handlers** trigger restarts only when unit files change, avoiding unnecessary downtime.

### Data Flow

```
User → ai-master:8090 (Raphael Runner)
         │
         ├─→ z170n:8080  (Qwen2.5-Coder, tool-calling)
         ├─→ agx-orin:8080 (Qwen4-35B, large context)
         ├─→ agx-orin:8880 (Kokoro TTS → audio response)
         └─→ orin-nano    (GPT-SoVITS TTS → audio response)
```

The Raphael Runner on ai-master acts as the orchestrator, routing inference requests to the appropriate backend based on task type. Chat history persists on a shared mount (`/mnt/raphael-state/`). Retired services (`hermes-*`, `skillclaw-*`) are explicitly disabled to prevent port conflicts or resource contention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:30 AM EST.*
