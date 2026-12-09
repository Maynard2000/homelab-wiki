# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, vision-language models, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI), Python venv |
| `z170n` | `z170n.yml` | llama-server (GTX 1080 Ti) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)

The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** quantized model with full GPU offload (`--n-gpu-layers 99`) on the GTX 1080 Ti.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 24 576 tokens
- **KV-cache:** `q8_0` quantized for both K and V
- **Chat template:** custom Jinja file (`qwen2.5-coder-tools.jinja`)
- **Alias:** `qwen2.5-coder-14b`
- **Parallelism:** 1 slot (`--parallel 1`)

The playbook also **stops and disables** `snap.ollama.listener` to prevent VRAM contention on the single GPU.

### llama-server on agx-orin (Qwen4-35B-A3B)

A second llama.cpp CUDA server running the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards). Deployed under `/opt/llama.cpp` with models in `/opt/models`.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` for K and V
- **Flash attention:** enabled (`-fa on`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Offload strategy:** token embeddings pinned to CPU (`-ot per_layer_token_embd=CPU`), all other layers to GPU (`-ngl 99`)
- **Load mode:** `mmap` with lazy loading (`--lazy-mode on`)
- **Metrics:** enabled (`--metrics`)

### Kokoro-82M TTS (agx-orin)

A lightweight ONNX-based text-to-speech sidecar running on the same AGX Orin. Uses the **Kokoro-82M** model with a custom "Great Sage Crystalline DSP" post-processing pipeline (pitch lift, pre-emphasis, multi-tap reverb).

- **Port:** `8880`
- **Framework:** FastAPI + `kokoro-onnx` + `soundfile`
- **Venv:** `/opt/raphael-multimodal/venv`
- **Model files:** `/opt/raphael-multimodal/tts/kokoro/`
- **DSP params:** mathematically fitted gains and tap delays in `raphael_dsp.json`

### GPT-SoVITS v2/v3 TTS (orin-nano)

A full voice-cloning TTS engine deployed on the Orin Nano edge node. Cloned from the RVC-Boss repository and installed into a dedicated Python venv at `/opt/gpt-sovits/venv`.

- **CUDA:** JetPack 6 / CUDA 12.6 with custom aarch64 PyTorch 2.8.0 wheels
- **Dependencies:** ffmpeg, sox, cuDNN 9, OpenBLAS, cuSPARSELt
- **Adapter directory:** `/opt/raphael-multimodal/tts`
- **Lock file:** `.jp6_cudss0_locked` confirms successful CUDA availability check

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—tasks use `creates:` guards, `state: present`, and systemd `daemon_reload` to ensure safe re-runs.

### systemd Units

| Service | Unit Name | User | Restart Policy |
|---------|-----------|------|----------------|
| z170n llama-server | `llama-server.service` | `maynard` | `always` / 5s |
| agx-orin llama-server | `llama-server.service` | `maynard` | `always` / 5s |
| Raphael Runner | user-level unit | `maynard` (linger) | systemd default |

### Data Flow

1. **User → ai-master** (Raphael Runner on `:8090`) — chat/tool requests enter here.
2. **Raphael Runner → z170n:8080** or **agx-orin:8080** — inference requests routed to the appropriate llama-server based on model/task.
3. **Raphael Runner → agx-orin:8880** — TTS requests sent to Kokoro sidecar.
4. **Raphael Runner → orin-nano** — voice-cloning TTS via GPT-SoVITS.

### Key Paths

- **z170n:** `/home/maynard/ai-stack/` (llama.cpp build + models)
- **agx-orin:** `/opt/llama.cpp/` (build), `/opt/models/` (GGUF shards)
- **orin-nano:** `/opt/gpt-sovits/` (repo + venv)
- **Shared multimodal:** `/opt/raphael-multimodal/` (TTS servers, adapters)

### Recent Orchestrator Changes

The latest commit (`350d283`) adds a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate, improving how the Raphael Runner manages concurrent conversations and tool-call routing across the inference nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:07 PM EST.*
