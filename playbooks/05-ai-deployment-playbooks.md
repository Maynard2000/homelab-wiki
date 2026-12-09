# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, vision-language models, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| **ai-master** | `ai-master.yml` | Raphael Runner (FastAPI web app), Python venv with OpenAI/FastAPI/uvicorn |
| **z170n** | `z170n.yml` | llama-server (GTX 1080 Ti), Qwen2.5-Coder with tool-calling template |
| **agx-orin** | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B-A3B), Kokoro-82M TTS with fitted DSP |
| **orin-nano** | `deploy-gpt-sovits.yml`, `finetune-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine, raphael-tts, gpt-sovits-backend |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)
The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)
An OpenAI-compatible inference server built from the llama.cpp repository. It serves quantized models with full GPU offload on the GTX 1080 Ti. The playbook clones the llama.cpp repo, creates an `ai-stack` and `models` directory under the AI user, and deploys a **Qwen2.5-Coder tool-calling Jinja chat template** (`qwen2.5-coder-tools.jinja`) that enables structured function-call output. The systemd unit (`llama-server.service`) starts after `network-online.target` and runs as a system-level service.

### llama-server on agx-orin (Qwen4-35B-A3B)
A CUDA-accelerated inference server running the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, 2-file GGUF split). Key configuration:

- **Port:** `8080`, bound to `0.0.0.0`
- **Context:** 32,768 tokens
- **GPU offload:** all layers (`-ngl 99`) with flash attention (`-fa on`)
- **KV-cache quantization:** `q8_0` for both keys and values
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Offload:** token embedding layer pinned to CPU (`-ot per_layer_token_embd=CPU`)
- **Lazy loading** and `mmap` mode for fast startup on Jetson unified memory

Runs as user `maynard`, restarts on failure with a 5-second backoff. Depends on `jetson-clocks.service` to ensure GPU clocks are set before inference starts.

### Kokoro-82M TTS (agx-orin)
A lightweight ONNX-based text-to-speech sidecar running on port **8880**. Uses the `kokoro-onnx` library with the Kokoro v1.0 model and voices bundle. What makes this deployment unique is the **fitted Great Sage DSP** layer—mathematically optimized post-processing parameters stored in `raphael_dsp.json`:

- Pitch lift: 1.08
- Pre-emphasis: 0.085
- Three-tap reverb (8ms/15.5ms/24ms with gains 0.315/0.216/0.128)
- Stereo width: 6.8ms
- MSE loss: 0.201

The server is a FastAPI app at `/opt/raphael-multimodal/tts/server.py` that lazily loads the model on first request, applies DSP, and returns WAV audio.

### GPT-SoVITS (orin-nano)
A full TTS engine (v2/v3) deployed from the RVC-Boss repository. The playbook installs JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels (aarch64), locks cuDSS and cuSPARSELt runtime libraries, and creates a dedicated venv at `/opt/gpt-sovits/venv`. The `finetune-gpt-sovits.yml` playbook handles fine-tuning on verified Great Sage voice clips—stopping inference services first to free the Orin Nano's unified memory for training.

---

## 3. How It's Wired Together

### Deployment Flow

All services are deployed via Ansible playbooks targeting specific hosts. The pattern is consistent:

1. **Directory setup** — create model/service directories owned by `maynard`
2. **Code clone** — shallow git clone of the upstream repo (llama.cpp, GPT-SoVITS)
3. **Dependency install** — venv creation, pip installs with version pinning
4. **Systemd unit** — write `.service` file to `/etc/systemd/system/`, enable and start
5. **Handler restart** — notify handler restarts the service on config change

### Data Flow

```
User → ai-master (Raphael Runner :8090)
         ├──→ z170n llama-server (Qwen2.5-Coder, tool-calling)
         ├──→ agx-orin llama-server (:8080, Qwen4-35B)
         └──→ agx-orin Kokoro TTS (:8880)
orin-nano GPT-SoVITS (fine-tuned voice synthesis)
```

The Raphael Runner on ai-master acts as the orchestrator, routing inference requests to the appropriate backend. The z170n and agx-orin servers expose OpenAI-compatible APIs, while TTS services return audio directly.

### Key Ports

| Service | Port | Node |
|---------|------|------|
| Raphael Runner | 8090 | ai-master |
| llama-server (Qwen4) | 8080 | agx-orin |
| Kokoro TTS | 8880 | agx-orin |

### Memory & Resource Management

The Orin Nano's unified memory is a constraint. The `finetune-gpt-sovits.yml` playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` before training begins, then the services are restarted afterward. On the AGX Orin, llama-server uses `--load-mode mmap` and `--lazy-mode on` to minimize resident memory, with the token embedding layer offloaded to CPU to free GPU memory for attention layers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:57 PM EST.*
