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
| **orin-nano** | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine, CUDA 12.6 PyTorch wheels |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)

The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** quantized model with full GPU offload (`--n-gpu-layers 99`) on the GTX 1080 Ti. Key configuration:

- **Port:** `8080` (bound to `0.0.0.0`)
- **Context size:** 24,576 tokens
- **KV cache:** quantized to `q8_0` for both K and V
- **Chat template:** custom Jinja tool-calling template (`qwen2.5-coder-tools.jinja`)
- **Parallelism:** 1 slot
- **Systemd unit:** `llama-server.service`, `Restart=always`, `RestartSec=5`

The playbook also **disables `snap.ollama.listener`** to prevent VRAM contention on the single GPU.

### llama-server on agx-orin (Qwen4-35B-A3B)

A CUDA-accelerated inference server on the Jetson AGX Orin serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (split GGUF). This is the heaviest model in the stack. Key configuration:

- **Port:** `8080` (bound to `0.0.0.0`)
- **Context size:** 32,768 tokens
- **KV cache:** `q8_0` for K and V, flash attention enabled (`-fa on`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Offload strategy:** `per_layer_token_embd=CPU` (embedding layer on CPU to save VRAM)
- **Load mode:** `mmap` with `--lazy-mode on` for memory-efficient startup
- **Metrics & slots:** enabled for observability
- **Systemd unit:** `llama-server.service`, ordered after `jetson-clocks.service`

### Kokoro-82M TTS (agx-orin)

A lightweight text-to-speech sidecar using the **Kokoro-82M ONNX** model with a custom "Great Sage Crystalline DSP" post-processing pipeline. Deployed via `deploy-orin-kokoro.yml`:

- **Port:** `8880`
- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` in `/opt/raphael-multimodal/tts/kokoro/`
- **DSP parameters:** mathematically fitted pitch lift (1.08), pre-emphasis (0.085), three-tap reverb, stereo widening—all stored in `raphael_dsp.json`
- **Runtime:** FastAPI server in the shared `/opt/raphael-multimodal/venv` virtualenv

### GPT-SoVITS v2/v3 TTS (orin-nano)

A higher-fidelity voice cloning TTS engine deployed via `deploy-gpt-sovits.yml`. The playbook handles the full dependency chain:

- **System libs:** ffmpeg, sox, OpenBLAS, CUDA 12.6 libraries, cuDNN 9
- **Python venv:** `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 and Torchaudio wheels (aarch64)
- **Dependency locking:** torch/torchaudio are force-reinstalled after all pip installs to prevent version drift; cuDSS and cuSPARSELt runtime libs are pinned
- **Verification:** a post-install assertion confirms `torch.cuda.is_available()` passes

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

All services are deployed via **Ansible playbooks** run from the control node. Each playbook is idempotent—tasks use `creates:` guards, `state: present`, and systemd `daemon_reload` to ensure safe re-runs.

### Service Topology

| Node | Service | Port |
|------|---------|------|
| **ai-master** | Raphael Runner | `8090` (localhost only) |
| **z170n** | llama-server (Qwen2.5-Coder) | `8080` |
| **agx-orin** | llama-server (Qwen4-35B) | `8080` |
| **agx-orin** | Kokoro TTS | `8880` |

### Data Flow

1. **User → ai-master:** Chat requests hit the Raphael Runner on port `8090`.
2. **ai-master → inference nodes:** The Runner forwards prompts to the appropriate llama-server endpoint (z170n or agx-orin) via OpenAI-compatible API calls.
3. **Inference nodes → ai-master:** Model responses stream back through the Runner.
4. **TTS requests:** Audio synthesis is routed to Kokoro (agx-orin:8880) or GPT-SoVITS (orin-nano) depending on voice profile.

### Systemd & Persistence

Every service runs as a **system-level systemd unit** (except Raphael Runner, which is user-level with linger). All inference servers use `Restart=always` with a 5-second restart delay. The agx-orin llama-server is ordered after `jetson-clocks.service` to ensure the GPU is clocked before model loading begins.

### Key Directories

- **z170n:** `/home/maynard/ai-stack/` (llama.cpp build, models, templates)
- **agx-orin:** `/opt/llama.cpp/` (build), `/opt/models/` (GGUF files), `/opt/raphael-multimodal/` (TTS)
- **orin-nano:** `/opt/gpt-sovits/` (repo, venv,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:43 AM EST.*
